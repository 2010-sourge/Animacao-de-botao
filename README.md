# 🔗 Botão Compartilhar

Um botão de compartilhamento animado que, ao ser clicado, expande e revela ícones de redes sociais com animação suave — desenvolvido com HTML, CSS e JavaScript.

---

## 📸 Preview

> Fundo branco/cinza claro com textura de ondas. Botão central com ícone **✕** (fechar/compartilhar) expandido, revelando 5 ícones circulares lado a lado: **Facebook**, **Twitter**, **Instagram**, **GitHub** e **YouTube**.

---

## 🚀 Tecnologias

- **HTML5**
- **CSS3** (animação de expansão)
- **Font Awesome** (ícones das redes sociais)

---

## 📁 Estrutura do Projeto

```
botao-compartilhar/
├── index.html
├── style.css
```

---

## ⚙️ Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/botao-compartilhar.git
   ```

2. Acesse a pasta do projeto:
   ```bash
   cd botao-compartilhar
   ```

3. Abra o `index.html` no navegador ou via **Live Server** no VS Code:
   - Acesse em: `http://127.0.0.1:5500/index.html`

---

## 🎯 Funcionalidades

- Botão principal com ícone de fechar (**✕**) que serve como gatilho
- Ao clicar, os ícones de redes sociais se expandem horizontalmente com animação
- Ao clicar novamente, os ícones recolhem (toggle)
- Cada ícone é um link clicável para a respectiva rede social

---

## 🌐 Redes Sociais Incluídas

| Rede Social | Ícone |
|-------------|-------|
| Facebook    | f     |
| Twitter     | 🐦    |
| Instagram   | 📷    |
| GitHub      | 🐙    |
| YouTube     | ▶     |

---

## 🎨 Design

- Fundo: branco/cinza claro com textura de raios irradiantes
- Botões: círculos brancos com sombra suave (neumorfismo leve)
- Ícones nas cores originais de cada rede social
- Botão ✕: cinza neutro
- Animação: `transform: scale` + `opacity` ou `max-width` para expansão

---

## 📌 Observações

- O projeto roda na porta `5500` via Live Server (VS Code)
- Título da aba: **Botão Compartilhar**
- Não requer dependências além do Font Awesome (via CDN)

---

## 📄 Licença

Este projeto está sob a licença [MIT](LICENSE).
