# Controle Baseado em Gestos para Ações Simples no Computador

Projeto da disciplina de **Processamento de Sinais (Processamento de Imagens)**.
Classifica gestos de mão em imagens e os mapeia para ações do computador (volume, brilho, mudo).

## Resumo do método
1. Pré-processamento: filtro gaussiano, limiarização de Otsu e morfologia.
2. Características: HOG + momentos de Hu → SVM e Random Forest.
3. CNN pequena treinada nas imagens.
4. Avaliação com divisão **por voluntário** (acurácia, F1 por classe, matriz de confusão).
5. Mapeamento gesto → ação com filtro de estabilidade e demo com webcam.

## Dataset
[LeapGestRecog](https://www.kaggle.com/datasets/gti-upm/leapgestrecog) (Kaggle): 10 voluntários × 10 gestos, ~20.000 imagens infravermelhas (Leap Motion).
O dataset **não** está neste repositório; o notebook baixa via API do Kaggle.

## Como rodar (VS Code)
Pré-requisitos: Python 3.10 a 3.12 e as extensões **Python** e **Jupyter** do VS Code.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Depois abra `controle_gestos.ipynb`, clique em **Select Kernel** (canto superior direito) e escolha o Python da pasta `.venv`. Rode as células em ordem. Na hora do download, o notebook pede o token do Kaggle (a caixa não mostra o que você digita).

## Resultados
Preencha após rodar:

| Modelo | Acurácia (teste) |
|---|---|
| HOG + Hu + SVM | _a preencher_ |
| HOG + Hu + Random Forest | _a preencher_ |
| CNN | _a preencher_ |

## Limitações
As imagens são infravermelhas, com fundo escuro; em webcam comum o desempenho cai por diferença de domínio.

## Autoria
Lívia Lima · CEFET/RJ
