# 🎨 Fundo Mágico - Gerador de Backgrounds com IA

Um projeto web interativo que utiliza inteligência artificial para gerar backgrounds personalizados baseados em descrições textuais. Descreva o que você imagina e veja a magia acontecer!

## ✨ Funcionalidades

- **Geração de Backgrounds**: Descreva o background desejado em texto e receba código HTML/CSS pronto para uso
- **Preview em Tempo Real**: Visualize o resultado instantaneamente na tela
- **Código Limpo**: Receba o código HTML e CSS formatado e pronto para implementação
- **Interface Responsiva**: Funciona perfeitamente em desktop e dispositivos móveis
- **Design Moderno**: Interface elegante com gradientes e animações suaves

## 🚀 Como Usar

1. **Descreva seu Background**: No campo de texto, descreva o background que você deseja
   - Exemplo: "um gradiente azul suave que vai do azul claro para o azul escuro"
   - Exemplo: "um fundo com estrelas brilhantes em um céu noturno roxo"

2. **Clique em Gerar**: Pressione o botão "Gerar Background Mágico"

3. **Visualize o Resultado**: Veja o preview do background aplicado na tela

4. **Copie o Código**: Use o código HTML e CSS gerado em seus projetos

## 🛠️ Tecnologias Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **API**: n8n (Automação de workflow)
- **Fontes**: Google Fonts (Roboto Mono)
- **Design**: CSS Grid, Flexbox, Gradientes CSS

## 🔧 Sobre o n8n

Este projeto utiliza o **n8n** como backend para processar as requisições de geração de backgrounds. O n8n é uma ferramenta de automação de workflow que permite conectar diferentes serviços e APIs.

### 📅 Teste Gratuito do n8n

**A partir de hoje, o n8n oferece 14 dias de teste gratuito!**

- ✅ Acesso completo a todas as funcionalidades
- ✅ Sem necessidade de cartão de crédito
- ✅ Crie workflows ilimitados
- ✅ Conecte com mais de 200 integrações
- ✅ Hospedagem na nuvem incluída

[Comece seu teste gratuito do n8n aqui](https://n8n.io/)

## 📁 Estrutura do Projeto

```
fundo-magico-szpc/
├── index.html              # Página principal
├── src/
│   ├── css/
│   │   ├── reset.css       # Reset de estilos
│   │   ├── estilos.css     # Estilos principais
│   │   └── responsivo.css  # Media queries
│   ├── js/
│   │   └── index.js        # Lógica JavaScript
│   └── images/
│       └── bg.JPG          # Imagem de fundo
└── README.md               # Este arquivo
```

## 🚀 Como Executar Localmente

1. **Clone o repositório**:
   ```bash
   git clone [url-do-repositorio]
   cd fundo-magico-szpc
   ```

2. **Abra o arquivo**:
   - Abra o arquivo `index.html` em seu navegador
   - Ou use um servidor local:
   ```bash
   # Com Python
   python -m http.server 8000
   
   # Com Node.js
   npx serve .
   ```


## 🔌 Configuração da API

O projeto está configurado para usar uma webhook do n8n. Para usar sua própria instância:

1. Crie um workflow no n8n
2. Configure uma webhook como trigger
3. Adicione um nó de IA para processar a descrição
4. Atualize a URL no arquivo `src/js/index.js`:
   ```javascript
   const response = await fetch("SUA_URL_WEBHOOK_AQUI", {
   ```

## 🎨 Personalização

### Cores e Temas
Edite o arquivo `src/css/estilos.css` para personalizar:
- Cores do gradiente do botão
- Cores de fundo
- Tipografia
- Espaçamentos

### Funcionalidades
Adicione novas funcionalidades em `src/js/index.js`:
- Validação de entrada
- Histórico de backgrounds
- Exportação de códigos
- Temas personalizados

## 📱 Responsividade

O projeto foi desenvolvido com foco em responsividade:
- **Desktop**: Layout em grid com duas colunas
- **Tablet**: Adaptação automática do layout
- **Mobile**: Layout em coluna única otimizado


## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 👨‍💻 Autor

Desenvolvido como parte da **Semana do Zero ao Programador Contratado**.

---

**💡 Dica**: Experimente diferentes descrições para ver a variedade de backgrounds que podem ser gerados! A IA é criativa e pode surpreender você com resultados únicos.
# fundo-magico
# fundo-magico
