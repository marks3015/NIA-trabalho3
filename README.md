# Trabalho 3 - Noções de Inteligência Artificial

Rede Convolucional e Transfer Learning na base CIFAR-10.

**Integrantes:**
- Marcus Flávio Gonçalves da Silva - 200023764
- Luiz Fernando Almeida Pinheiro - 221021151

## O que foi feito

Treinamos um MLP (baseline) e aplicamos transfer learning com VGG16 e ResNet18 pré-treinadas no ImageNet. Também testamos dropout e regularização L2.

## Base de dados

CIFAR-10: 60.000 imagens 32x32 de 10 classes (avião, carro, pássaro, gato, cervo, cachorro, sapo, cavalo, navio, caminhão).

Pré-processamento: resize para 224x224 e normalização [-1, 1]. Divisão: 40k treino, 10k validação, 10k teste.

## Modelos e resultados

| Modelo | Acurácia |
|--------|----------|
| MLP (256, 128) | 52.0% |
| VGG16 | 84.6% |
| ResNet18 | 78.1% |
| VGG16 + Dropout + L2 | 82.7% |

## Arquivos

- `trabalho3_cifar10.ipynb` - notebook com o código
- `trabalho3_cifar10.pdf` - PDF do notebook
