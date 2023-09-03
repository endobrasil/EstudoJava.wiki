Fundamentos da Programação Orientada a Objetos com Java
	Introdução
	Conceito de POO
	Classes
	Pacotes
	Visibilidade dos recursos
	Getter e Setters
	Construtores
	Enums
	UML

Pilares da Programação Orientada a Objetos em Java
	Pilares do POO
	Encapsulamento
	Herança
	Abstração
	Polimorfismo
	Interface

desafio????
https://web.dio.me/lab/criando-seu-primeiro-projeto-pratico-com-orientacao-a-objetos-em-java/learning/0e0920e5-7c19-4d63-a714-e5c3ce48b54a


Conhecendo Collections Java
caraca ela organizou a aula no git, que perfeição #!S2!
https://github.com/cami-la/collections-java-api-2023
	Introdução e Pré-Requisitos
		conhecer sintaxe básica java
		OO
		IDE
	Conhecendo a Hierarquia do Collection Framework API Java
		Agrupa muintos elementos dentro de uma mesma estrutura, parece com o array.
		Um famework.
		Não aceita tipos primitivos, somente classes.		
	Entendendo o Generics Type
	Conhecendo as interfaces Comparable e Comparator

list
	List Interface
	Hands On: Iniciando o projeto e enviando para o GitHub
	Operações Básicas List
		1. Lista de Tarefas
			Crie uma classe chamada "ListaTarefas" que possui uma lista de tarefas como atributo. Cada tarefa é representada por uma classe chamada "Tarefa" que possui um atributo de descrição. Implemente os seguintes métodos:

			* adicionarTarefa(String descricao): Adiciona uma nova tarefa à lista com a descrição fornecida.
			* removerTarefa(String descricao): Remove uma tarefa da lista com base em sua descrição.
			* obterNumeroTotalTarefas(): Retorna o número total de tarefas na lista.
			* obterDescricoesTarefas(): Retorna uma lista contendo a descrição de todas as tarefas na lista.

		2. Carrinho de Compras:
			Crie uma classe chamada "CarrinhoDeCompras" que representa um carrinho de compras online. O carrinho deve ser implementado como uma lista de itens. Cada item é representado por uma classe chamada "Item" que possui atributos como nome, preço e quantidade. Implemente os seguintes métodos:

			* adicionarItem(String nome, double preco, int quantidade): Adiciona um item ao carrinho com o nome, preço e quantidade especificados.
			* removerItem(String nome): Remove um item do carrinho com base no seu nome.
			* calcularValorTotal(): Calcula e retorna o valor total do carrinho, levando em consideração o preço e a quantidade de cada item.
			* exibirItens(): Exibe todos os itens presentes no carrinho, mostrando seus nomes, preços e quantidades.


		1. Catálogo de Livros
			Crie uma classe chamada "CatalogoLivros" que possui uma lista de objetos do tipo "Livro" como atributo. Cada livro possui atributos como título, autor e ano de publicação. Implemente os seguintes métodos:

			* adicionarLivro(String titulo, String autor, int anoPublicacao): Adiciona um livro ao catálogo.
			* pesquisarPorAutor(String autor): Pesquisa livros por autor e retorna uma lista com os livros encontrados.
			* pesquisarPorIntervaloAnos(int anoInicial, int anoFinal): Pesquisa livros publicados em um determinado intervalo de anos e retorna uma lista com os livros encontrados.
			* pesquisarPorTitulo(String titulo): Pesquisa livros por título e retorna o primeiro livro encontrado.

		2. Soma de Números
			Crie uma classe chamada "SomaNumeros" que possui uma lista de números inteiros como atributo. Implemente os seguintes métodos:

			* adicionarNumero(int numero): Adiciona um número à lista de números.
			* calcularSoma(): Calcula a soma de todos os números na lista e retorna o resultado.
			* encontrarMaiorNumero(): Encontra o maior número na lista e retorna o valor.
			* encontrarMenorNumero(): Encontra o menor número na lista e retorna o valor.
			* exibirNumeros(): Retorna uma lista contendo todos os números presentes na lista.


		1. Ordenação de Pessoas
			Crie uma classe chamada "OrdenacaoPessoas" que possui uma lista de objetos do tipo "Pessoa" como atributo. Cada pessoa possui atributos como nome, idade e altura. Implemente os seguintes métodos:

			* adicionarPessoa(String nome, int idade, double altura): Adiciona uma pessoa à lista.
			* ordenarPorIdade(): Ordena as pessoas da lista por idade usando a interface Comparable.
			* ordenarPorAltura(): Ordena as pessoas da lista por altura usando um Comparator personalizado.


		2. Ordenação de Números
			Crie uma classe chamada "OrdenacaoNumeros" que possui uma lista de números inteiros como atributo. Implemente os seguintes métodos:

			* adicionarNumero(int numero): Adiciona um número à lista.
			* ordenarAscendente(): Ordena os números da lista em ordem ascendente usando a interface Comparable e a class Collections.
			* ordenarDescendente(): Ordena os números da lista em ordem descendente usando um Comparable e a class Collections.
		
	Operações Básicas List: testando os métodos
	Pesquisa List
	Pesquisa List: testando os métodos
	Ordenação List
	Ordenação List: testando os métodos
Set Interface
	Operações Básicas Set
	Operações Básicas Set: testando os métodos
	Pesquisa Set
	Pesquisa Set: testando os métodos
	Ordenação Set
	Ordenação Set: testando os métodos

Map Interface
	Operações Básicas Map
	Operações Básicas Map: testando os métodos
	Pesquisa Map
	Pesquisa Map - testando os métodos
	Ordenação Map
	Ordenação Map - testando os métodos
	Pesquisa Ordenação - testando os métodos



Ganhando Produtividade com Stream API
https://github.com/digitalinnovationone/ganhando_produtividade_com_Stream_API_Java
	Introdução
	Programação imperativa X Programação Declarativa
	Lambda Expressions
	Method Reference

Stream API na Prática
	Functional Interface (@FuncionalInterface)
	Functional Interface - Consumer<T>
	Functional Interface - Supplier<T>
	Functional Interface - Function<T,R>
	Functional Interface - Predicate<T>
	Functional Interface - BinaryOperator<T>
	Desafio! Conheça as operações do Stream API
	Extra: Conhecendo a Class Optional<T>
	Extra: Utilizando a Class Optional<T> em um projeto real


Desafios de Código: Aperfeiçoe Sua Lógica e Pensamento Computacional
	Apresentação
	PBL, Lógica e Pensamento Computacional
		Aprendizado baseado em problemas
	A Linguagem é Só Um Detalhe... Como Resolver Desafios de Código

Ai tem que copiar e fazer os desafios né...


Introdução a Banco de Dados Relacionais (SQL)
https://github.com/pamelaborges/dio-bd-relacional
	Apresentação Pessoal
	Apresentação do Curso
	Conceitos Básicos e Estrutura do Banco de Dados Relacional
		@ACID
	Introdução e Conceitos Básicos de SQL
	MER e DER: Modelagem de Bancos de Dados
		-> app.creately.com
	Configuração do Ambiente
		-> clients.cloudclusters.io
Modelagem de dados relacionais
	Tabelas, Colunas e Registros
	Operações CRUD: Insert e SELECT
	Operações CRUD: Update e Delete
	Alterando e Excluindo Tabelas
	Chaves Primárias e Estrangeiras
Normalização de Dados


Introdução a Banco de Dados NoSQL
https://github.com/pamelaborges/dio-db-nosql
