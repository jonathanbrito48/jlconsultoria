# JL Consultoria

Este é o repositório oficial do site estático da JL Consultoria.

## 🚀 Sobre o Projeto

O projeto consiste em um site estático simples, desenvolvido com tecnologias web padrão (HTML, CSS, JavaScript), e hospedado gratuitamente no [GitHub Pages](https://pages.github.com/).

## ⚙️ Deployment (Implantação)

A implantação do site é totalmente automatizada usando **GitHub Actions**.

O fluxo de trabalho, definido em `.github/workflows/static.yml`, é responsável por publicar o conteúdo no GitHub Pages.

### Gatilhos de Deployment

O processo de implantação é acionado automaticamente quando uma das seguintes condições é atendida:

1.  **Push na branch `main`**: Qualquer alteração enviada para a branch principal (`main`) iniciará um novo deploy.
2.  **Manualmente**: É possível iniciar o deploy a qualquer momento através da aba "Actions" no GitHub, selecionando o workflow "Deploy static content to Pages" e clicando em "Run workflow".

### Como o Workflow Funciona

O fluxo de trabalho realiza os seguintes passos:

1.  **Checkout**: Clona o código do repositório.
2.  **Setup Pages**: Configura o ambiente para a implantação no GitHub Pages.
3.  **Upload Artifact**: Empacota todo o conteúdo do repositório como um "artefato" de deploy.
4.  **Deploy to GitHub Pages**: Publica o artefato no ambiente do GitHub Pages, tornando as alterações visíveis no site.

## ✏️ Como Contribuir

Para atualizar o conteúdo do site, basta fazer as alterações nos arquivos (HTML, CSS, imagens, etc.) e enviar um `push` para a branch `main`. A automação cuidará do resto.

```bash
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git

# 2. Faça suas alterações

# 3. Adicione, comite e envie as alterações
git add .
git commit -m "Descreva suas alterações"
git push origin main
```

Após o push, o workflow será executado e o site será atualizado em poucos minutos.