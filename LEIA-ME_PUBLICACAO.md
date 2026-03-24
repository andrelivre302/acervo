# Acervo Digital PGE - Publicação na Web

Este documento explica como publicar o site do Acervo Digital da PGE gratuitamente, fazendo com que fique disponível para qualquer computador do mundo via URL (sem precisarem ter os arquivos na própria máquina).

O site já foi totalmente construído utilizando HTML, CSS e JavaScript puros ("Vanilla"), permitindo que seja hospedado em *qualquer* servidor web estático.

Abaixo estão as 3 melhores opções gratuitas para publicação imediata:

---

## 🚀 Opção 1: GitHub Pages (A Rota Tradicional e Institucional)

GitHub Pages é a solução ideal se a sua infraestrutura for baseada no GitHub. Se houver planos para integrar o código ao versionamento oficial da equipe de TI, esta é a porta de entrada.

**Passo a passo:**
1. Crie uma conta gratuita no [GitHub](https://github.com/).
2. Clique em **"New repository"** para criar um novo repositório. Dê um nome, por exemplo: `acervo-pge`.
3. No seu computador, na pasta do projeto (`acervo-pge-web`), inicie o git e suba os arquivos, ou simplesmente arraste todos os arquivos (`index.html`, `style.css`, `script.js` e `data.json`) para a interface Web do GitHub.
4. Confirme (Commit) os arquivos.
5. No GitHub, vá para a aba **"Settings"** do repositório correspondente.
6. Na barra lateral esquerda, clique em **"Pages"**.
7. Na seção "Build and deployment" -> "Source", selecione **"Deploy from a branch"**.
8. Em "Branch", selecione a branch `main` e a pasta `/(root)` e clique em "Save".
9. Em 2 minutos, seu site estará disponível na internet como: `https://[seu-usuario].github.io/acervo-pge`

---

## 🚀 Opção 2: Netlify (Mais Rápida de Todas - "Arrastar e Soltar")

Para exibir imediatamente sem mexer com controle de versão (Git).

**Passo a passo:**
1. Crie uma conta no [Netlify](https://app.netlify.com/drop).
2. Na página principal ("Sites" ou Netlify Drop), basta pegar **a pasta inteira** `acervo-pge-web` no seu explorador de arquivos e **arrastar e soltar** dentro do painel do Netlify.
3. O deploy será realizado em 5 segundos.
4. O Netlify disponibilizará para você uma URL criptografada tipo: `https://magnificent-acervo-748x.netlify.app`. 
5. Você poderá alterar o nome para algo como `https://acervo-pge.netlify.app` na área de "Site settings" > "Change site name".

---

## 🚀 Opção 3: Vercel (Excelente e Rápido)

Semelhante ao Netlify e GitHub Pages, muito moderno.

**Passo a passo:**
1. Acesse o [Vercel](https://vercel.com/) e crie sua conta.
2. Você pode instalar o `Vercel CLI` para rodar os comandos localmente, ou conectar com o seu GitHub.
3. Se estiver usando o GitHub (recomendado), conecte a conta ao Vercel, selecione o repositório `acervo-pge` e clique em "Import".
4. O Vercel fará todo resto do trabalho e te entregará um link como `https://acervo-pge.vercel.app` instantaneamente.

---

## 📍 Hospedagem Institucional (Servidores da PGE)

Quando for o momento de ir para o domínio oficial (`pge.sp.gov.br` ou `pge.ac.gov.br`), o pessoal de TI só precisará fazer o seguinte:
1. Adicionar os 4 arquivos na pasta pública de um servidor Web moderno da Instituição (Nginx, Apache, IIS).
2. Ao acessar os arquivos pela rede externa, o site funcionará já integrado.
3. Substituir futuramente o `data.json` por uma rota de API (`fetch("https://api.pge.gov.br/atos")`). Nada na interface e estrutura CSS precisará ser refeito.
