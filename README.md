# Projeto: Sistema de Recomendação por Imagens Digitais

O objetivo foi o desenvolvimento de um **sistema de recomendação visual** utilizando deep learning, envolvendo o treinamento de uma rede neural para classificar imagens e a implementação de um sistema de recomendação por similaridade visual.

-----

### 💡 Desafio do Projeto

O desafio consiste em:

  * **Treinar uma rede neural** para classificar imagens em 4 classes de objetos: **camiseta**, **sapato**, **relógio** e **bolsa**.
  * Utilizar **transfer learning** com o modelo `EfficientNetB0`.
  * Implementar um sistema de **recomendação por similaridade visual** com base na classe prevista.
  * Permitir que o usuário envie uma imagem externa e receba sugestões visuais semelhantes.


### 📁 Estrutura do Projeto

```
sistema-recomendacao-imagens/
├── camiseta/
├── sapato/
├── relogio/
├── bolsa/
├── sistema_recomendacao_imagens.ipynb
└── README.md
```

-----

### 📄 Etapas do Projeto

1.  **Organização do dataset**: Imagens separadas por categoria em pastas específicas.
2.  **Data augmentation**: Geração de imagens aumentadas para melhorar a robustez do modelo.
3.  **Extração de embeddings**: Utilização do EfficientNetB0 para transformar imagens em vetores numéricos.
4.  **Treinamento da rede de classificação**: Rede treinada para identificar a classe correta entre as 4 categorias.
5.  **Sistema de recomendação visual**: Busca por similaridade com base nos embeddings e na classe prevista.

-----

### ▶️ Como Executar o Projeto

Este projeto foi desenvolvido e testado no **Google Colab**. Siga os passos abaixo para executá-lo:

#### Passo 1: Configure o Ambiente

  * Clone este repositório para o seu ambiente local ou copie os arquivos para o Google Colab.
  * Se estiver fora do Colab, instale as dependências necessárias com o `pip`:
    ```bash
    pip install tensorflow scikit-learn matplotlib Pillow
    ```
  * Abra o notebook `sistema_recomendacao.ipynb` no Google Colab.

#### Passo 2: Prepare o Dataset

  * Faça o upload de suas imagens para cada uma das categorias no Colab, usando o código `from google.colab import files` conforme indicado no notebook.
  * Aplique a técnica de *data augmentation* para gerar imagens aumentadas.

#### Passo 3: Treine o Modelo e Gere o Sistema de Recomendação

  * Execute as células do notebook para extrair os embeddings das imagens. O sistema irá gerar os arquivos `embeddings.npy` e `image_paths.json`.
  * Treine o modelo de classificação com o comando:
    ```python
    history = model.fit(train_gen, validation_data=val_gen, epochs=10)
    ```

#### Passo 4: Teste com uma Imagem Externa

  * Faça o upload de uma imagem externa para testar o sistema.
  * Use a função `classify_image()` para classificar a imagem:
    ```python
    classify_image("nome_da_imagem.jpeg")
    ```
  * Use a função `recommend_by_class_and_similarity()` para obter as recomendações:
    ```python
    recommend_by_class_and_similarity("nome_da_imagem.jpeg")
    ```

-----

### 📋 Resultados Esperados

  * A imagem enviada será classificada em uma das 4 categorias (**camiseta**, **sapato**, **relógio**, **bolsa**).
  * O sistema retornará as imagens mais semelhantes visualmente dentro da mesma classe prevista.
-----

### 📋 Fontes

  * DIO — Desafio de Recomendação por Imagens
  * [GitHub @Cantalixto](https://github.com/Cantalixto/desafios-bairesdev/tree/main/sistema-recomendacao-imagens)