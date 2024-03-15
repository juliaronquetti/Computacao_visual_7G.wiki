## Atividade 3 (Formatos de imagem)
## Júlia Ronquetti Rodrigues - 10389531

# **Enunciado**
Nessa semana, vimos que os processos de amostragem e quantização são realizados para converter dados contínuos (capturados por sensores de aquisição de imagens) em dados discretos, resultando na geração de imagens digitais.

A discretização converte uma função contínua f(s, t) em uma matriz bidimensional f(x, y) com MxN elementos, sendo:

M: Número de linhas da imagem.
N: Número de colunas da imagem.
(x, y): Coordenadas discretas.
x = 0, 1, 2, …, M – 1.
y = 0, 1, 2, …, N – 1.
Cada elemento da matriz bidimensional (e da imagem digital) corresponde a um pixel.

No entanto, quando trabalhamos com arquivos de imagem (isto é, o conteúdo desses arquivos é interpretado como a representação de uma imagem digital), eles raramente armazenam apenas as informações dos pixels que formam a imagem.

Sabendo disso, escolha um formato de arquivo de imagem e descreva como o conteúdo do arquivo é organizado. Na descrição, detalhe as principais seções do formato de arquivo de imagem escolhido.


# **Resposta**

### Arquivo de imagem PNG
A sigla significa “Portable Network Graphics” e consiste em um formato de imagem utilizado no ambiente web. A estrutura desse tipo de arquivo PNG é o bitmap. Além disso, seus grandes diferenciais estão na capacidade da imagem não perder a qualidade no caso de compressão e na capacidade de suportar a transparência.
Esse tipo de arquivo possui um cabeçalho que sempre se inicia com os decimais {{{137 80 78 71 13 10 26 10 }}}, isso indica que o restante do arquivo contém uma única imagem PNG, consistindo em uma série de partes começando com uma parte IHDR e terminando com uma parte IEND.
As outras informações aparecem em blocos e pedaços, como:
* IHDR: Esse deve ser o primeiro bloco após o cabeçalho e contém informações cruciais sobre a imagem, como largura, altura, profundidade de cor, tipo de paleta, método de compressão e filtro. É essencial para interpretar corretamente os dados da imagem.
* PLTE: Se a imagem usar uma paleta de cores, esta seção contém as informações sobre essa paleta. Cada entrada na paleta corresponde a uma cor específica usada na imagem.
* IDAT: A seção IDAT armazena os dados reais da imagem. Esses dados são comprimidos usando um algoritmo zlib, e podem ser distribuídos em vários blocos IDAT, se necessário.
* IEND: Esse é o bloco final. Sua presença indica que todas as seções necessárias foram processadas.

https://www.futuraexpress.com.br/blog/o-que-e-png/
https://www.adobe.com/br/creativecloud/file-types/image/raster/png-file.html#:~:text=PNG%3A%20perguntas%20frequentes-,O%20que%20%C3%A9%20um%20arquivo%20PNG%3F,de%20fundo%20transparentes%20ou%20semitransparentes.
https://docs.fileformat.com/pt/image/png/
https://www.w3.org/TR/PNG-Chunks.html