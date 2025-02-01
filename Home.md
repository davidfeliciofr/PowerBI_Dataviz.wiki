![Power BI - Visualização com HTML e SVG]

img:https://drive.google.com/file/d/1Tl9hSuZ7JVeEU9X_cSHTEdmrEgEdKe_C

# Power BI - Visualização com HTML e SVG

Este repositório contém um exemplo de como integrar **HTML** e **SVG** no **Power BI** para criar **visualizações personalizadas**. O principal exemplo abordado é a construção de um **gráfico de área dinâmico**, gerado através de uma **medida DAX** e renderizado no visual **HTML Content**.

---

## 🚀 Objetivo

O objetivo deste exemplo é demonstrar como transformar uma série temporal de valores em um **gráfico de área** usando apenas **DAX** e **HTML/SVG**, permitindo maior personalização das visualizações dentro do Power BI.

---

## 🛠️ Tecnologias Utilizadas

- **Power BI**: Plataforma de análise e visualização de dados.
- **DAX (Data Analysis Expressions)**: Linguagem de fórmulas usada para criar medidas e cálculos no Power BI.
- **HTML + CSS**: Linguagens para estruturação e estilo de conteúdo na web.
- **SVG (Scalable Vector Graphics)**: Formato gráfico vetorial usado para desenhar gráficos dinâmicos.

---

## 📌 Como Funciona

### 1️⃣ Construção da Medida DAX

A medida DAX cria um **elemento SVG dinâmico**, baseado em valores de uma série temporal. A conversão do gráfico de **linha** para **área** é feita utilizando a tag `<polygon>` do SVG.

#### 🔹 Código DAX da Medida

```DAX
// Definição da cor da área
VAR LineColor = "#01B8AA"

// Definição das datas mínima e máxima
VAR XMinDate = MIN(dCalendario[Date])
VAR XMaxDate = MAX(dCalendario[Date])

// Obtém os valores mínimo e máximo do faturamento
VAR YMinValue = MINX(VALUES(dCalendario[Date]), CALCULATE([Faturamento]))
VAR YMaxValue = MAXX(VALUES(dCalendario[Date]), CALCULATE([Faturamento]))

// Construção dos pontos X e Y normalizados dentro de um viewBox 100x100
VAR SparklineTable = ADDCOLUMNS(
    SUMMARIZE(dCalendario, dCalendario[Date]),
    "X", INT(100 * DIVIDE(dCalendario[Date] - XMinDate, XMaxDate - XMinDate)),
    "Y", INT(100 * DIVIDE([Faturamento] - YMinValue, YMaxValue - YMinValue))
)

// Concatenação dos pontos para a linha
VAR Lines = CONCATENATEX(SparklineTable, [X] & "," & 100-[Y], " ", [Date])

// Fechamento da área para o gráfico
VAR BaseLine = "0,100 " & Lines & " 100,100"

// Criação do SVG final com preenchimento e borda
VAR SVGImageURL = 
    "<svg xmlns='http://www.w3.org/2000/svg' width='100%' height='100%' viewBox='0 0 100 100' preserveAspectRatio='none'>" &
     "<polygon fill='" & LineColor & "' fill-opacity='0.5' stroke='" & LineColor & 
     "' stroke-width='0.5' points='" & BaseLine & "'/></svg>"

RETURN SVGImageURL
