# Modelagem Via Redes Neurais da Capacidade de Sistemas de Armazenamento com Baterias em Smart Grids Isoladas com Fontes Renováveis

<img width="682" height="512" alt="image" src="https://github.com/user-attachments/assets/b303ec90-b07d-49ed-85d5-ed866cc50e41" />


Artigo científico apresentado no **CLAGTEE 2017**, propondo uma Rede Perceptron Multicamadas (PMC) para estimar a capacidade de armazenamento e o tempo remanescente de vida útil de bancos de baterias chumbo-ácido em operação isolada, mitigando limitações de modelos empíricos tradicionais.

## Contexto e Autoria
- **Evento:** 12th Latin-American Congress on Electricity Generation and Transmission (CLAGTEE 2017)
- **Autoria:** M. S. Pereira, P. B. Leite Neto, O. R. Saavedra, S. L. Lima (UFMA)
- **Apoio:** CNPq
- **Estudo de caso:** microrrede FV isolada da Ilha Grande (Humberto de Campos, MA) — 31 kWp FV, gerador diesel de 48 kVA e banco de baterias (2 *strings* com 60 baterias de 1200 Ah em série), com histórico de monitorização de 3,34 anos (amostragem horária).

## Metodologia e Arquitetura

<img width="705" height="566" alt="image" src="https://github.com/user-attachments/assets/ba6fcda9-0a24-409e-8ae7-9b21a27b2ccd" />

- **Ferramenta:** MATLAB (RNA *feedforward* supervisionada — PMC).
- **Entradas:** tensão, corrente de descarga, estado de carga (SOC) e Ah transferido.
- **Saídas:** capacidade ($C_d$, com limiar de fim de vida em 0,8) e tempo remanescente até ao fim da vida útil.
- **Configuração da rede (Tabela 2):** 2 camadas escondidas (50 e 25 neurónios, ativação tangente hiperbólica — TH), saída linear, taxa de aprendizagem $\eta = 0,01$ e critério de paragem EQM de $10^{-7}$.
- **Divisão dos dados:** 80% treino e 20% validação (15.000 e 3.000 registos indicados na Tabela 1 do artigo).

## Validação e Resultados
- **RNA-1 (sem filtragem prévia):** atingiu 121 épocas (~50 min), com 95% de acerto em $C_d$ (com indícios de *overfitting*) e 98% no tempo remanescente.
- **RNA-2 (após mineração/filtragem de valores repetidos):** eliminou o *overfitting* observado em $C_d$, alcançando **99% de acerto** tanto em $C_d$ como no tempo remanescente.

| Modelo | Vida Útil Estimada (anos) |
| :--- | :---: |
| **RNA-2** | 3,35 |
| **Schiffer** | 3,29 |

