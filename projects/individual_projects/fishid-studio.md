# fishid-studio

**Overview:** Open-source Computer Vision & Deep Learning platform for Marine Fish Identification, Fisheries Electronic Monitoring (EM), Video Tracking (ByteTrack + SAM 2) & Biometry | Visão Computacional e Monitoramento Pesqueiro

| Attribute | Value |
| --- | --- |
| Repository | [hamids-ai-automations/fishid-studio](https://github.com/hamids-ai-automations/fishid-studio) |
| Live website | https://fishid.tech |
| Visibility | public |
| Status | fork |
| Creation date | 2026-11-29 |
| Last update | 2026-11-29 |
| Last push | 2026-11-29 |
| Default branch | main |
| License | MIT |
| Primary language | Python |
| Stars / Forks / Watchers | 0 / 0 / 0 |
| Issues (open / closed) | 0 / 0 |
| Pull requests (open / merged) | 0 / 0 |
| Releases | 0 |
| Contributors | 15 |
| Size | 11783 KB |
| Topics | - |

## Objectives

<p align="center">
  <img src="docs/fishid_aquarium_banner.gif" alt="FishID Studio — Aquário Animado de Espécies Marinhas" width="100%"/>
</p>

## Features

No explicit feature list found in the README.

## Technical architecture

- **Top-level directories:** .github, backend, docs, frontend, infra, tests
- **Total files (tracked in default branch):** 107
- **CI workflows:** .github/workflows/ci.yml, .github/workflows/issue-assign.yml, .github/workflows/pr-issue-triage.yml, .github/workflows/publish-containers.yml, .github/workflows/terraform-validate.yml
- **Test files detected:** 26

## Languages and technologies

| Language | Bytes |
| --- | --- |
| Python | 360580 |
| Jupyter Notebook | 92527 |
| HCL | 69151 |
| PowerShell | 10905 |
| Dockerfile | 1210 |

**Frameworks / libraries detected:** Streamlit

**Dependencies:** none detected

## Important source files

- `backend/main.py`
- `backend/requirements.txt`
- `docker-compose.yml`
- `frontend/app.py`
- `frontend/requirements.txt`
- `infra/terraform/kill_switch/main.py`
- `infra/terraform/kill_switch/requirements.txt`

## Installation and setup

No installation instructions found in the README.

## Deployment

Firebase/other hosting declared via homepage field: https://fishid.tech

## Documentation links

- https://fishid.tech
- https://doi.org/10.5281/zenodo.24451918
- https://zenodo.org/badge/1467922496.svg
- http://localhost:8080`
- http://localhost:8000/docs`
- https://www.linkedin.com/in/viniciecomp
- https://contrib.rocks/image?repo=viniciusscience/fishid-studio
- https://doi.org/10.5281/zenodo.24451918}

## Development status

Fork of another project; see upstream for original authorship.

## Associated contributions

- Open issues: 0
- Merged pull requests: 0
- Releases: 0

## Related projects

- hamids-ai-automations/github-profile-master-record
- hamids-ai-automations/marvis-streamlit-dashboard
- hamids-ai-automations/agentshield-ai
- hamids-ai-automations/seo-intelligence-ai
- hamids-ai-automations/adwaste-intelligence

## Known issues and limitations

No limitations documented in the README.

## Future development opportunities

No roadmap documented in the README.

## README source

Full README: https://github.com/hamids-ai-automations/fishid-studio/blob/main/README.md

```markdown
<p align="center">
  <img src="docs/fishid_aquarium_banner.gif" alt="FishID Studio — Aquário Animado de Espécies Marinhas" width="100%"/>
</p>

<h1 align="center">🐟 FishID Studio</h1>

<p align="center">
  🇧🇷 <strong>Português</strong> &nbsp;·&nbsp; 🇺🇸 <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://fishid.tech"><img src="https://img.shields.io/badge/🌐_Acessar_Plataforma_Ao_Vivo-fishid.tech-0A385C?style=for-the-badge" alt="Acessar FishID Studio em fishid.tech"/></a>
  &nbsp;
  <a href="https://github.com/viniciusscience/fishid-studio/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/📦_Modelo_Benchmark-Release_v1.0.0-0F766E?style=for-the-badge" alt="Modelo Benchmark v1.0.0"/></a>
</p>

<p align="center">
  <img src="frontend/assets/logos/univali_logo.png" alt="UNIVALI — Universidade do Vale do Itajaí" height="64" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="frontend/assets/logos/lema_logo.png" alt="LEMA — Laboratório de Estudos Marinhos Aplicados" height="58" />
</p>

<p align="center">
  <strong>Pesquisa de Mestrado em Computação Aplicada · UNIVALI · LEMA (Laboratório de Estudos Marinhos Aplicados)</strong><br/>
  Modelo Deep Learning para Identificação de Espécies de Peixes Marinhos<br/>
  <strong>Autor:</strong> <a href="https://github.com/viniciusscience"><strong>José Vinícius da Silva de Souza</strong></a> &nbsp;·&nbsp; <strong>Coautor e Orientador:</strong> <a href="https://github.com/rodrigosantana"><strong>Prof. Dr. Rodrigo Sant'Ana</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11"/>
  <img src="https://img.shields.io/badge/Deep_Learning-ConvNeXt--Tiny-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras ConvNeXt-Tiny"/>
  <img src="https://img.shields.io/badge/Frontend-Streamlit_+_PixiJS_v8-0F766E?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit + PixiJS v8"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/ONU_ODS_14-Vida_na_%C3%81gua-0A97D9?style=for-the-badge" alt="ODS 14 Vida na Água"/>
  <a href="https://github.com/viniciusscience/fishid-studio/actions/workflows/ci.yml"><img src="https://github.com/viniciusscience/fishid-studio/actions/workflows/ci.yml/badge.svg" alt="CI Status"/></a>
  <a href="https://doi.org/10.5281/zenodo.24451918"><img src="https://zenodo.org/badge/1467922496.svg" alt="DOI"/></a>
  <img src="https://img.shields.io/badge/License-MIT-062135?style=for-the-badge" alt="Licença MIT"/>
  <a href="https://github.com/sponsors/viniciusscience"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"/></a>
</p>

**FishID Studio** é uma plataforma aberta de visão computacional voltada à **identificação automatizada de grandes peixes migratórios marinhos** por meio de fotos, câmera de celular e vídeos. O projeto nasceu como pesquisa de mestrado em Computação Aplicada, combinando rigor científico (*ConvNeXt-Tiny*, explicabilidade via *Grad-CAM*, auto-segmentação *YOLO-World + SAM 2* e rastreamento *ByteTrack*) com uma interface imersiva em **PixiJS v8 WebGL** responsiva para empresas, pesquisadores e ciência cidadã.

---

## 🐟 Classificação Automática de Espécies em Tempo Real

Identificação inteligente de **10 grandes espécies pelágicas migratórias** (atuns, agulhões, espadarte e dourado-do-mar) com nome popular, nome científico, grupo taxonômico e ranking Top-3 de probabilidades:

<p align="center">
  <img src="docs/fishid_classificacao_demo.gif" alt="FishID Studio — Demonstração de Classificação de Espécies (UNIVALI · LEMA)" width="92%"/>
</p>

---

## 🎬 Demonstração Real — Monitoramento Eletrônico & Biometria no Convés

Análise automatizada de vídeos reais de embarcações pesqueiras (**Monitoramento Eletrônico — EM**), realizando **contagem consolidada de indivíduos**, **medição de comprimento ponta a ponta acompanhando a curvatura do corpo**, **margem de erro estimada (±%)** e **calibração interativa `px ↔ cm`**:

<p align="center">
  <img src="docs/fishid_em_demo.gif" alt="FishID Studio — Demonstração Real de Monitoramento Eletrônico (UNIVALI · LEMA)" width="92%"/>
</p>

<p align="center">
  <img src="docs/em_biometria_destaque_1.jpg" alt="FishID Studio — Biometria Ponta a Ponta em Convés Diurno (UNIVALI · LEMA)" width="92%"/><br/>
  <sub><i>Auditoria visual em recolhimento diurno: contorno automático do corpo inteiro e curva da coluna vertebral.</i></sub>
</p>

<p align="center">
  <img src="docs/em_biometria_destaque_2.jpg" alt="FishID Studio — Biometria de Alta Qualidade em Recolhimento Noturno (UNIVALI · LEMA)" width="92%"/><br/>
  <sub><i>Auditoria visual em recolhimento na madrugada: medição de alta qualidade (±3,2%) com 0% de oclusão.</i></sub>
</p>

---

## 🌊 Destaques Visuais do Aquário Interativo

A interface traz um aquário **WebGL 60 FPS** construído com **PixiJS v8** e malha deformável (`PIXI.MeshRope`), onde grandes espécies pelágicas fotorrealistas nadam com ondulação orgânica de cauda, raios cáusticos de luz solar e colunas de microbolhas atrás dos painéis translúcidos:

| Marlim-azul (*Makaira nigricans*) | Agulhão-vela (*Istiophorus platypterus*) | Dourado-do-mar (*Coryphaena hippurus*) | Albacora-laje (*Thunnus albacares*) |
| :---: | :---: | :---: | :---: |
| <img src="frontend/assets/bg/marlin_real.png" alt="Marlim-azul" height="72"/> | <img src="frontend/assets/bg/sailfish_real.png" alt="Agulhão-vela" height="72"/> | <img src="frontend/assets/bg/mahi_real.png" alt="Dourado-do-mar" height="72"/> | <img src="frontend/assets/bg/tuna_real.png" alt="Albacora-laje" height="72"/> |

---

## 🌍 Alinhamento com os ODS da ONU (Agenda 2030)

Esta pesquisa contribui diretamente para os **Objetivos de Desenvolvimento Sustentável (ODS)** da ONU:

- **🌊 ODS 14 — Vida na Água:** apoia a conservação e o uso sustentável dos oceanos e recursos marinhos, facilitando o monitoramento taxonômico de grandes peixes migratórios e o combate à pesca predatória ou não reportada.
- **⚙️ ODS 9 — Indústria, Inovação e Infraestrutura:** aplica Inteligência Artificial de ponta de forma aberta e acessível ao setor pesqueiro e acadêmico.
- **♻️ ODS 12 — Consumo e Produção Responsáveis:** fortalece a rastreabilidade e a transparência na identificação de espécies marinhas.

---

## 🐠 Espécies Reconhecidas Atualmente (10 Espécies Pelágicas)

O modelo atual foi treinado com mais de **6.200 imagens** distribuídas entre 10 grandes espécies migratórias:

| # | Nome Popular (PT-BR) | Nome Científico | Grupo |
| :-: | :--- | :--- | :--- |
| 1 | **Dourado-do-mar** | *Coryphaena hippurus* | Pelágico |
| 2 | **Agulhão-vela (Peixe-vela)** | *Istiophorus platypterus* | Peixe de bico |
| 3 | **Agulhão-branco (Marlim-branco)** | *Kajikia albida* | Peixe de bico |
| 4 | **Bonito-listrado** | *Katsuwonus pelamis* | Atum |
| 5 | **Agulhão-negro (Marlim-azul)** | *Makaira nigricans* | Peixe de bico |
| 6 | **Agulhão-verde (Bico-longo)** | *Tetrapturus pfluegeri* | Peixe de bico |
| 7 | **Albacora-branca** | *Thunnus alalunga* | Atum |
| 8 | **Albacora-laje** | *Thunnus albacares* | Atum |
| 9 | **Albacora-bandolim** | *Thunnus obesus* | Atum |
| 10 | **Espadarte (Meca)** | *Xiphias gladius* | Peixe de bico |

---

## ✨ Principais Recursos

- **🌊 Aquário WebGL Realista (`PixiJS v8`):** peixes pelágicos fotorrealistas com nado articulado via `MeshRope`, 3 planos de profundidade, raios cáusticos e colunas de microbolhas.
- **📸 Captura pela Câmera do Celular e Upload:** interface 100% responsiva pensada para uso rápido em campo, embarcações e empresas.
- **🐠 Galeria Interativa:** navegação sob demanda com filtro por espécie e sorteio instantâneo para demonstração.
- **🎥 Análise de Vídeos (MP4 / MOV):** anotação automática frame a frame com OpenCV, conversão H.264 via `ffmpeg`, re
```
