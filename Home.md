
![](https://drive.google.com/file/d/1Tl9hSuZ7JVeEU9X_cSHTEdmrEgEdKe_C

Power BI - Visualização com HTML e SVG

Este repositório contém um exemplo de como utilizar **HTML e SVG** dentro do **Power BI** para criar **visualizações personalizadas**. O principal exemplo abordado é a construção de um **gráfico de área dinâmico**, gerado através de uma **medida DAX** e renderizado no visual **HTML Content**.

---

## 🚀 Objetivo

O objetivo é demonstrar como transformar uma série temporal de valores em um **gráfico de área** utilizando apenas DAX e HTML/SVG, permitindo um maior nível de personalização dentro do Power BI.

---

## 🛠️ Tecnologias Utilizadas

- **Power BI**  
- **DAX (Data Analysis Expressions)**  
- **HTML + CSS**  
- **SVG (Scalable Vector Graphics)**  

---

## 📌 Como Funciona

### 1️⃣ Construção da Medida DAX  

A medida cria um **elemento SVG dinâmico**, baseado em valores de uma série temporal. A conversão do gráfico de **linha** para **área** é feita utilizando a tag `<polygon>` do SVG.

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
```

---

### 2️⃣ Configuração no Power BI  

1. **Criar uma medida no Power BI** com o código acima.  
2. **Definir a categoria de dados** da medida como **"Image URL"**.  
3. **Adicionar o visual HTML Content** ao relatório.  
4. **Inserir a medida no visual** e ajustar os tamanhos conforme necessário.  

---

## 🎨 Resultado Final  

O resultado será um **gráfico de área responsivo** dentro do Power BI, adaptando-se dinamicamente aos dados filtrados.

---

## 🔗 Como Contribuir  

Se quiser contribuir com melhorias ou novos exemplos de **visualizações personalizadas**, siga os passos:

```bash
# Clonar o repositório
git clone https://github.com/davidfeliciofr/PowerBI_Dataviz.git

# Criar um novo branch
git checkout -b minha-feature

# Fazer alterações e commit
git add .
git commit -m "Adicionando nova visualização SVG"

# Enviar as mudanças
git push origin minha-feature
```

Depois, basta abrir um **Pull Request**! 🚀

---

## 📜 Licença  

Este projeto é distribuído sob a licença **MIT**.

```

Esse markdown cobre desde a **explicação da medida DAX**, **passos no Power BI**, até **como contribuir no repositório GitHub**. Se precisar de ajustes ou quiser adicionar mais alguma seção, me avise! 🚀
