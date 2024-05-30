# Produto
---

## A Struct
Um produto é uma mercadoria que o mercado possa vender.
No projeto, um produto é representado pela struct abaixo:
```c
typedef struct produto {
	int codigo;
	char nome[MAX_TAMANHO_NOME];
	char marca[MAX_TAMANHO_MARCA];
	char categoria[MAX_TAMANHO_CATEGORIA];
	float custo_pacote;
	int qnt_por_pacote;
	float preco_unitario;
	int qnt_minima;
	bool status;
} produto;

```

As constantes `MAX_TAMANHO_NOME, `MAX_TAMANHO_MARCA` e `MAX_TAMANHO_CATEGORIA` são os limites de suas respectivas strings e são definidos em `produto.h`.

## Como ela é utilizada

Todos os produtos são armazenados em um vetor global alocado dinâmicamente chamado `lista_produtos`, quando uma função altera a base de registros, ela altera este vetor diretamente. 

Ao lado do vetor `lista_produtos` está a variável `n_produtos_cadastrados`, ela, como o nome já diz, armazena o número de produtos cadastrados. A imagem abaixo melhor ilustra como estas duas variáveis trabalham juntas:

![produtos](https://github.com/matheus20337/projeto-3o-semestre/assets/149222182/5b079001-3f02-40f5-aee8-621fdb57b7fb)
