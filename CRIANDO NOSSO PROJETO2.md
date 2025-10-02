=======================================================================================================================================================

	RESUMOS
	¨¨¨¨¨¨¨

**Frontend # Backend**

──> Frontend: interface com o usuário — onde o conteúdo, visual, navegação e interatividade acontecem.
──> Backend: API que processa dados, faz autenticação, manipula banco de dados, regras de negócio, armazenamento, etc.


**Por que criar o frontend separado do backend?**

1. Organização - Código frontend e backend ficam em pastas/projetos distintos.
2. Escalabilidade - É possível escalar ou trocar o backend sem mexer no frontend (e vice-versa).
3. Deploy independente - Pode subir o frontend num serviço (Vercel, Netlify) e o backend numa API separada (Heroku, AWS).
4. Tecnologias específicas - Next.js é uma framework React focada em frontend + SSR; Koa é um framework backend para APIs.
5. Times diferentes - Equipes podem trabalhar separadamente no frontend e backend.


**Frontend vs Backend**

──> Frontend: npx create-next-app gera um projeto Next.js completo, com configuração pronta, estrutura de pastas,
scripts no package.json, exemplos, tipos (TS), etc.

──> Backend: o backend com Koa.js é mais customizável e simples inicialmente, não tem um CLI oficial que crie o
projeto com toda essa configuração. Então, você cria a pasta com mkdir e vai montando a estrutura na mão, instalando
as dependências e configurando os arquivos.



**Linguagens # Biclioteca # Framework**

──> Linguagem de Programação - é o idioma que o programador usa para escrever o código. Ela define regras,
sintaxe, palavras-chave, para você dar instruções para o computador.
	Exemplo: TypeScript, JavaScript, Python, Java.

──> Biblioteca - Conjunto de funções e ferramentas prontas que você pode usar para facilitar seu código. 
Você escolhe quando e como usar as funções da biblioteca.
	Exemplo: React, Konva.js

	React é uma biblioteca para construir interfaces visuais (componentes, botões, páginas).
	Konva.js é uma biblioteca que ajuda a desenhar e manipular o canvas (desenhos, imagens, textos).

──> Framework - é um conjunto mais completo que dita uma estrutura e fluxo de como você deve organizar seu
projeto. Ele controla a execução do seu programa e você “entra” nele para adicionar funcionalidades. Um
framework já traz padrões, regras, funcionalidades prontas, e você segue essa estrutura.

	Exemplo: Next.js
	Next.js é um framework que usa React para construir aplicativos web.


**Analogia**

──> Linguagem: é o inglês.
──> Biblioteca: é um dicionário que você consulta quando precisa.
──> Framework: é um manual de montagem de móveis que te diz passo a passo como montar, com peças já separadas.


=======================================================================================================================================================

	COMANDOS WINDOWS
	¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨
1. criar diretório: mkdir Nome\_Projeto
2. deletar diretório: rmdir /s Nome\_Projeto
3. listar diretórios: dir
4. entrar na pasta: cd Nome\_Pasta
5. retornar para pasta anterior: cd ..
6. retornar para pasta raiz: cd /


=======================================================================================================================================================

	CRIANDO NOSSO PROJETO
	¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨

**Estrutura do Nosso Projeto**
──> C:\\Users\\SeuUsuario\\Projects\\Sketchus

	Sketchus				(dir)
	|
	├──> frontend				(Next projeto)
	└──> backend				(Konva projeto)


**Criando Pasta do Projeto - SKETCHUS**

──> C:\\Users\\SeuUsuario\\Projects\\Sketchus
|
└──> 	cd /
	cd Users/Usuário
	mkdir Projects			
	cd Projects
	mkdir Sketchus
	cd Sketchus


**Criando Frontend (Next APP) do Projeto**
|
└──>	cd /
	cd Users\\SeuUsuario\\Projects\\Sketchus
	npx create-next-app@latest frontend

		TypeScript ✅
 		ESLint ✅
 		Tailwind CSS ✅
		src/ directory ✅
 		App Router ✅
		Turbopack **NO**
		Alias ✅ -> @/*


**Criando Backend (Konvas) do Projeto**
|
└──>	cd /


=======================================================================================================================================================

**Fazendo as Instalações Úteis do Frontend APP**
|
└──> 	cd /
	cd Users\\SeuUsuario\\Projects\\Sketchus
	cd frontend
	npm install axios zustand @auth0/nextjs-auth0	(instalando autenticação)

=======================================================================================================================================================

	UPLOAD NO GITHUB
	¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨

