# Tripartite XAI Engine

![Tripartite XAI Engine](docs/thumbnail.webp)

Persistência híbrida (MySQL + Qdrant + MinIO) para evidências de explicabilidade em visão computacional, com o artigo acadêmico, o pipeline ResNet50/Grad-CAM e a suíte de validação em um só repositório.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-ResNet50-EE4C2C?logo=pytorch&logoColor=white)
![Bancos](https://img.shields.io/badge/MySQL%20%2B%20Qdrant%20%2B%20MinIO-tripartite-4479A1)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Contexto: trabalho final da disciplina CCO - Banco de Dados do Programa de Pós-Graduação em Ciência da Computação da UNESP (junho a outubro de 2026). O pipeline nasceu no repositório [database-mestrado](https://github.com/EduardoLazaroo/database-mestrado) e foi integrado aqui ao artigo.

## Sobre

Em sistemas de IA explicável, mapas como o Grad-CAM costumam ser exibidos e descartados, ou salvos em pastas sem contexto. Isso impede auditar depois por que um modelo mudou de decisão. O trabalho propõe tratar essas explicações como dados de pesquisa de primeira classe, com rastreabilidade e recuperação.

A arquitetura divide a responsabilidade em três camadas: **MySQL 8.0** guarda metadados normalizados (experimentos, imagens, inferências, parâmetros de ruído, métricas e trilha de auditoria), **Qdrant** indexa os embeddings de 2048 dimensões da penúltima camada da ResNet50 para busca por similaridade de cosseno, e **MinIO** armazena imagens e heatmaps como objetos, evitando BLOBs no banco relacional.

O experimento usa 100 imagens do Oxford-IIIT Pet (10 raças × 10) com quatro variantes cada (original, ruído gaussiano σ = 0,08, desfoque raio 2,0 e brilho × 1,2), totalizando 400 inferências e 300 comparações baseline × perturbação classificadas por nível de risco.

![Arquitetura híbrida](evidencias/figure_3.png)

## Funcionalidades

- Inferência ResNet50 (`IMAGENET1K_V2`) com Grad-CAM na `layer4`.
- Perturbações controladas e métricas de estabilidade (IoU do Grad-CAM, delta de confiança, mudança de classe).
- Persistência transacional (SQLAlchemy), vetorial (Qdrant) e de objetos (MinIO) com URIs canônicas.
- Recuperação top-k por similaridade com filtros contextuais.
- Classificação de risco (LOW, MODERATE, HIGH, CRITICAL) e relatório de auditoria.
- Gráficos analíticos e interface web estática para inspeção.
- Suíte de validação (infraestrutura, esquema do banco e pipeline ponta a ponta).
- Geração do artigo em PDF no padrão ABNT (`gerar_artigo_pdf.py`).

## Demonstração

| Resumo do benchmark | Variantes e Grad-CAM |
|---|---|
| ![Painel](docs/screenshots/01-painel-resultados.png) | ![Galeria](docs/screenshots/02-galeria-gradcam.png) |

| Grad-CAM original | Sob ruído gaussiano | Sob desfoque |
|---|---|---|
| ![Original](evidencias/02_gradcam_original.png) | ![Ruído](evidencias/04_gradcam_gaussian.png) | ![Desfoque](evidencias/06_gradcam_blur.png) |

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Modelo e XAI | PyTorch, torchvision (ResNet50), Grad-CAM |
| Relacional | MySQL 8.0, SQLAlchemy, PyMySQL |
| Vetorial | Qdrant (HNSW, cosseno) |
| Objetos | MinIO (S3) |
| Análise | NumPy, scikit-learn, Matplotlib, Seaborn |
| Interface | HTML, CSS, JavaScript, Chart.js |
| Artigo | fpdf2 |
| Infraestrutura | Docker Compose |

## Estrutura do projeto

```
├── src/                     # pipeline: benchmark, processor, gradcam, noise, metrics,
│                            # persistence (MySQL/Qdrant), storage (MinIO), search, config
├── experiment_validation/   # verificação de infraestrutura, banco e pipeline
├── tools/                   # limpeza dos bancos, gráficos e exportação para a UI
├── sql/schema.sql           # DDL das tabelas relacionais
├── images/                  # 100 imagens do Oxford-IIIT Pet
├── reports/                 # JSON do benchmark usado no README e no artigo
├── assets/, evidencias/     # figuras do artigo
├── ui/                      # interface web estática
├── gerar_artigo_pdf.py      # compila o artigo (ABNT) em PDF
├── Artigo_Banco_Dados_Eduardo_Lazaro.pdf
├── 01_minha_poroposta.md, 02_base.md, 03_orientacoes_finais_banco_dados.md
├── RELATORIO_CRITICO.md     # revisão crítica do artigo
├── run_executa_tudo.py      # executa todas as etapas
└── docker-compose.yml
```

## Como executar

### Pré-requisitos

- Python 3.12
- Docker e Docker Compose

### Instalação

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt    # Linux/Windows (torch CPU)
# macOS: pip install torch==2.7.0 torchvision==0.22.0 e depois o restante do requirements
cp .env.example .env               # valores correspondem aos serviços do docker-compose
```

`DATABASE_DSN`, `MINIO_ACCESS_KEY` e `MINIO_SECRET_KEY` são obrigatórias; veja o [`.env.example`](.env.example).

### Rodando

```bash
docker compose up -d mysql qdrant minio

python src/benchmark.py --input images/ --output reports/ --audit-mode   # ~2 min em CPU
python tools/visualization.py --report reports/benchmark_<id>.json --output reports/figures
python tools/export_ui.py --report reports/figures
cd ui && python -m http.server 8080                                      # http://localhost:8080

python gerar_artigo_pdf.py        # gera Artigo_Banco_Dados_Eduardo_Lazaro.pdf
docker compose down -v
```

Alternativas: `python run_executa_tudo.py` (todas as etapas; use `--local` para rodar o benchmark fora do container) e `python experiment_validation/run_validation.py` (validação do ambiente).

## Resultados

Benchmark versionado em [`reports/benchmark_151d77a3.json`](reports/benchmark_151d77a3.json) (100 imagens, 400 inferências):

| Métrica | Resultado |
|---|---|
| Persistência média | 3.706 ms por imagem (4 inferências, 4 Grad-CAMs e uploads) |
| Recuperação top-5 | 53,1 ms |
| Armazenamento no MinIO | 218,06 MB |
| Overlap Grad-CAM médio | 0,8439 |
| Risco (300 comparações) | 283 LOW, 8 MODERATE, 1 HIGH, 8 CRITICAL (2,7%) |

Reexecução em dezembro de 2026 (macOS, CPU, containers locais): 400 inferências, 220,63 MB, overlap médio 0,846 e 283 LOW, 9 MODERATE, 8 CRITICAL. Persistência média de 597,6 ms por imagem e recuperação de 3,2 ms, o que mostra que os tempos dependem bastante do ambiente; as contagens de risco são estáveis.

O artigo em PDF cita outros valores de tempo e armazenamento (31,35 ms e 247,64 MB), vindos de uma execução anterior.

## Autor

**Eduardo Lázaro Roesler de Oliveira**: [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaroo/)

## Licença

Código distribuído sob a licença MIT. Veja [LICENSE](LICENSE). As imagens do Oxford-IIIT Pet Dataset seguem a licença original do dataset (CC BY-SA 4.0).
