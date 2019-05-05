![](https://i.imgur.com/xFwcubj.jpg)

Caso de Uso CDU1: Comprar livro

	Ator Principal: Cliente
	Fluxo Principal:
	1. O cliente realiza o login no sistema ebook.
	2. O cliente abre o catálogo de livros disponíveis.
	3. O cliente escolhe o livro do seu interesse.
	4. O sistema solicita os dados do cartão de crédito do cliente.
	5. O cliente informa os dados do seu cartão de crédito e confirma a compra.
	6. O sistema ebook valida a compra junto com o sistema da administradora do cartão.
	7. O livro foi inserido na biblioteca do cliente.

Caso de Uso CDU2: Incluir livro

	Ator Principal: Administrador
	Fluxo Principal:
	1. O sistema de ebook deseja incluir um novo livro no seu catálogo.
	2. O sistema de ebook paga à editora o valor referente a compra do livro.
	3. O administrador registra no sistema as informações do livro.
	4. O administrador do sistema define o preço do novo livro incluído no catálogo.
	5. O administrador atualiza oficialmente o catálogo do sistema ebook.
	
Caso de Uso CDU3: Excluir livro

	Ator Principal: Administrador
	Fluxo Principal:
	1. O sistema de ebook escolhe o livro que será excluído e o informa a editora.
	2. O sistema de ebook solicita ao seu administrador que exclua o livro.
	3. O administrador procura no banco de dados do sistema o livro escolhido.
	4. O administrador exclui o registro do livro do sistema.
	5. O administrador atualiza oficialmente o catálogo do sistema ebook.

