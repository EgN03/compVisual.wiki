# Imagens PNG

## Estrutura
<p>Arquivos png são divididos em 3 principais seções: Header chunk, Data chunk e EOF chunk.</p>



## Fontes: 
### [How PNG Works](https://medium.com/@duhroach/how-png-works-f1174e3cc7b7)


# Arquivos de imagens PCX

## Um pouco a imagem PCX
 O formato de arquivo de imagem PCX (Personal Computer eXchange) foi bastante popular nas décadas de 1980 e 1990, especialmente para gráficos de computador em sistemas baseados em DOS. Originado com o PC Paintbrush da ZSoft e popularizado pela Microsoft, o PCX foi inicialmente limitado a 16 cores devido às restrições da tecnologia EGA. No entanto, foi revisado para suportar até 256 cores com o VGA e, na última revisão, permitindo imagens de 24 bits, adequando-se à tecnologia gráfica moderna. PCX é adaptável a diferentes tipos de hardware de exibição e utiliza uma forma de compressão RLE, cuja eficácia varia de acordo com a complexidade da imagem e o número de cores utilizadas.

# Estrutura
## 1. Cabeçalho (Header):
* O cabeçalho é a primeira seção do arquivo PCX e contém informações importantes sobre a imagem, como largura, altura, número de cores e resolução. Geralmente, o cabeçalho tem 128 bytes de tamanho e possui uma estrutura fixa que armazena essas informações em campos específicos. O identificador 1 Ohm indica um arquivo PCX, mas o cabeçalho deve ser verificado antes da decodificação da imagem. A versão do PC Paintbrush varia, influenciando os requisitos de manipulação da imagem.

## 2. Dados de Imagem (Image Data):
* A seção de dados de imagem de um arquivo PCX sucede o cabeçalho e abriga os pixels que compõem a imagem. Tipicamente compactados utilizando o método de compactação Run-Length Encoding (RLE), onde as repetições de pixels são representadas por um valor de contador, em vez de armazenar cada pixel individualmente. Adicionalmente, as coordenadas X e Y definem a posição e o tamanho da imagem na tela, enquanto o início e o fim da imagem são determinados pelas coordenadas XStart, YStart, XEnd e YEnd. Este formato permite imagens de até 65.535x65.535 pixels.


### Fontes:
### [Adobe - Arquivos PCX.](https://www.adobe.com/br/creativecloud/file-types/image/raster/pcx-file.html)
### [Encyclopedia of Graphics File Formats” (Murray e vanRyper, 1996) ][Formato PCX - UFF](http://profs.ic.uff.br/~aconci/curso/FormatoPCX.htm)(https://vintageapple.org/macbooks/pdf/Graphics_File_Formats_Second_Edition_1996.pdf)