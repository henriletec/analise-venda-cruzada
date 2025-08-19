# Objetivo da Análise
Este projeto tem como seu principal objetivo identificar a oportunidade de lançarmos uma VENDA CRUZADA para o e-commerce (Olist), com análise no comportamento de compra dos clientes.

#### A análise visa responder a pergunta de negócio:

### *"Quais produtos ou categorias são comprados juntos com mais frequência?"*

# Dataset 
O conjunto de dados utilizado é bem conhecido no meio de análises, é o Olist Brazilian E-commerce Public Dataset disponível no Kaggle.
O dataset simula uma plataforma de e-commerce, sendo composto por inúmeras tabelas que se conectam por algumas chaves primárias.

As tabelas mais importantes para essa análise foram:


*olist_products_dataset.csv*

*olist_order_items_dataset.csv*


# Ferramentas

A análise foi realizada utilizando a Python, com as bibliotecas:

**Pandas**: *Manipulação, limpeza e agregação dos dados*

**Numpy**: *Operações algébricas*

**Itertools & collections**: *Para a lógica de contagem e combinação*


# Fluxo de Trabalho

Para iniciar a análise, eu unifiquei as tabelas **order_items** e **products**, foram unidas pela chave *product_id*, com o *merge*. Utilizei também o *left* para manter os dados.

Em seguida identifquei com o uso *.isna().sum()* que tinhamos na coluna *product_category_name* vários (1.603) valores nulos, então fizemos uma limpeza para garantirmos a qualidade e precisão da nossa análise.

Com os dados limpos, a próxima etapa foi a principal: encontrar os pares de produtos que os clientes compram juntos. Para isso, eu fiz o seguinte:
Primeiro, eu agrupei todos os produtos de cada pedido em uma única lista usando o *groupby*. Logo em seguida, corrigi um problema: *muitos clientes compravam dois ou mais produtos da mesma categoria*, então eu usei a função *set* para remover as categorias duplicadas de cada lista. Isso garantiu que minha análise se concentrasse apenas na venda cruzada (categorias diferentes).

Depois de preparar as listas de produtos de cada pedido, eu usei a ferramenta combinations para criar todos os pares possíveis de categorias. Por exemplo, se um pedido tinha (beleza_saude, esporte_lazer, perfumes), eu criei os pares (beleza_saude, esporte_lazer), (beleza_saude, perfumes) e (esporte_lazer, perfumes).

Em seguida, usei o *Counter* para fazer a contagem da frequência de cada par. A ferramenta é ideal para saber quantas vezes cada par de produtos apareceu nos pedidos. Por fim, eu converti o resultado para uma tabela (DF) e a ordenei, mostrando somente os 10 pares mais comprados.

Depois de fazer a contagem dos pares, o resultado ainda não era fácil de ler. A etapa final, então, foi organizar tudo para que a informação ficasse clara.

Eu usei o pandas para transformar os pares e suas frequências em uma tabela organizada (um DataFrame). Em seguida, eu separei a coluna de pares em duas, produto_1 e produto_2, para facilitar a visualização e o uso em um dashboard.

Depois de fazer a contagem dos pares, o resultado ainda não era fácil de ler. A etapa final, então, foi organizar tudo para que a informação ficasse clara.

Eu usei o pandas para transformar os pares e suas frequências em uma tabela organizada (um DataFrame). Em seguida, eu separei a coluna de pares em duas, *produto_1* e *produto_2*, para facilitar a visualização e o uso em um *dashboard*.

Por fim, eu ordenei a tabela pela frequência, da maior para a menor, e selecionei apenas os 10 primeiros pares. Esse passo foi fundamental para me dar a resposta final: uma lista direta e objetiva dos pares mais fortes para venda cruzada.


# Conclusão

Com a análise feita, conseguimos transformar dados brutos em uma grande resposta de negócio, clara e valiosa. Demonstrando os pares de produtos que os clientes mais compram juntos.

•	*Móveis e Decoração e Cama, Mesa e Banho é a principal combinação.*

•	*Pares lógicos, como Bebês e Brinquedos, **validaram** nossa análise.*

•	*Pares **inesperados**, como **Beleza e Saúde** com **Esporte e Lazer**, **abriram novas oportunidades de negócio**.*

O que poderia propor é a criação de uma promoção específica com os pares, *" Compre um item de decoração e ganhe 10% de desconto em qualquer produto cama,mesa e banho"*

Se um cliente dentro do site adiciona um produto de *bebê*, o sistema de recomendação poderia mostrar brinquedos que combinam com a faixa etária do produto.

Outro tipo de conclusão é em relação ao estoque, com produtos pares mais lógicos, como o nosso caso, *Móveis e decoração com cama mesa e banho*. Os produtos com pares de maior venda devem ter um estoque maior.

Podendo também criar dentro do site, alguns *Kits* de produtos já envolvendo os pares, ofertando um desconto ao comprar o kit completo.

Espero que tenham gostado, compreendido e tenha acrescentado como aprendizado para todos nós.