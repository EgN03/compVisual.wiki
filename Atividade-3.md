<!--# Imagens PNG

## Estrutura
<p>Arquivos png são divididos em 3 principais seções: Header chunk, Data chunk e EOF chunk.</p>



## Fontes: 
### [How PNG Works](https://medium.com/@duhroach/how-png-works-f1174e3cc7b7)-->


# Arquivos de imagens PCX

## Um pouco a imagem PCX
 O formato de arquivo de imagem PCX (Personal Computer eXchange) foi bastante popular nas décadas de 1980 e 1990, especialmente para gráficos de computador em sistemas baseados em DOS. Originado com o PC Paintbrush da ZSoft e popularizado pela Microsoft, o PCX foi inicialmente limitado a 16 cores devido às restrições da tecnologia EGA. No entanto, foi revisado para suportar até 256 cores com o VGA e, na última revisão, permitindo imagens de 24 bits, adequando-se à tecnologia gráfica moderna. PCX é adaptável a diferentes tipos de hardware de exibição e utiliza uma forma de compressão RLE, cuja eficácia varia de acordo com a complexidade da imagem e o número de cores utilizadas.

# Estrutura
## 1. Cabeçalho (Header):
* O cabeçalho é a primeira seção do arquivo PCX e contém informações importantes sobre a imagem, como largura, altura, número de cores e resolução. Geralmente, o cabeçalho tem 128 bytes de tamanho e possui uma estrutura fixa que armazena essas informações em campos específicos. O identificador 1 Ohm indica um arquivo PCX, mas o cabeçalho deve ser verificado antes da decodificação da imagem. A versão do PC Paintbrush varia, influenciando os requisitos de manipulação da imagem.

## 2. Dados de Imagem (Image Data):
* A seção de dados de imagem de um arquivo PCX sucede o cabeçalho e abriga os pixels que compõem a imagem. Tipicamente compactados utilizando o método de compactação Run-Length Encoding (RLE), onde as repetições de pixels são representadas por um valor de contador, em vez de armazenar cada pixel individualmente. Adicionalmente, as coordenadas X e Y definem a posição e o tamanho da imagem na tela, enquanto o início e o fim da imagem são determinados pelas coordenadas XStart, YStart, XEnd e YEnd. Este formato permite imagens de até 65.535x65.535 pixels.

## 3. Paleta de Cores (Color Palette)
* No final do arquivo PCX, normalmente após os dados de imagem, há uma paleta de cores que lista as cores usadas na imagem, principalmente se a imagem for colorida. Cada entrada na paleta é geralmente codificada em 24 bits (8 bits para vermelho, 8 bits para verde e 8 bits para azul), mas em alguns casos pode ser codificada em 8 bits (256 cores). A informação da paleta de cores dentro de um arquivo PCX varia de acordo com a versão do arquivo. A paleta EGA de 16 cores é usada para imagens CGA. Para imagens VGA de 256 cores, uma nova paleta é anexada ao final do arquivo. Detectar a presença da paleta VGA pode ser complicado, e sua localização varia dependendo do tamanho do arquivo. A paleta VGA é usada para exibir os dados de imagem, e se as cores não são exibidas corretamente, a paleta pode ser desativada alterando o número da versão no cabeçalho do arquivo. A paleta VGA é uma extensão da paleta EGA, com valores RGB que variam de 0 a 63, e é organizada em triples para cada uma das 256 cores possíveis.

## 4. Informações de Preenchimento (Padding)
* O formato PCX inclui informações de preenchimento para garantir que o tamanho total do arquivo seja um múltiplo de uma unidade específica, geralmente de 512 bytes. Esses bytes adicionais, geralmente preenchidos com zeros, vêm após a paleta de cores e não afetam a visualização da imagem. Embora o PCX seja conhecido por sua simplicidade, sua eficiência de compressão é limitada em comparação com formatos mais modernos, como JPEG ou PNG.

### Fontes:
### [Adobe - Arquivos PCX.](https://www.adobe.com/br/creativecloud/file-types/image/raster/pcx-file.html)
### [Formato PCX - UFF](http://profs.ic.uff.br/~aconci/curso/FormatoPCX.htm)
### [Encyclopedia of Graphics File Formats - Murray e vanRyper, 1996](https://vintageapple.org/macbooks/pdf/Graphics_File_Formats_Second_Edition_1996.pdf)

## Grupo - Comp. Paralela - 07N:
* Enrique Granado - 10276914
* Enzo Damato - 10175268
* Gabriel Santos - 10388025
* Paulo Henrique Camargo - 10389453


<img src="[![image](https://github.com/EgN03/compVisual/assets/83346303/16ea7446-754d-4363-87ba-ea0937abc8c5)](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExcjBhd3JucjNidm9jYm56MjhocWhraWdyanc4anZ3Zm92YTEzZmt5YyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/bZQvimlS7kuGc/giphy.gif)" >