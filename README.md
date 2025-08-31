# 📝 Notes App

Uma aplicação web simples e elegante para gerenciar notas, construída com HTML, Tailwind CSS e JavaScript vanilla. A aplicação oferece uma interface limpa para criar, editar e gerenciar notas com sincronização em tempo real usando Firebase Firestore.

## ✨ Características

- **Arquivo único**: Toda a funcionalidade contida em um único arquivo HTML
- **Design responsivo**: Interface moderna usando Tailwind CSS
- **Sincronização em tempo real**: Dados salvos e sincronizados via Firebase Firestore
- **Operações CRUD completas**: Criar, ler, atualizar e deletar notas
- **Interface intuitiva**: Design limpo e fácil de usar
- **Sem dependências**: Funciona diretamente no navegador

## 🚀 Demo

A aplicação está hospedada no Replit e pode ser acessada diretamente pelo navegador.

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura da aplicação
- **Tailwind CSS**: Framework CSS para estilização
- **JavaScript (ES6+)**: Lógica da aplicação e interação com APIs
- **Firebase Firestore**: Banco de dados NoSQL para armazenamento em tempo real
- **Google Fonts**: Fonte Inter para tipografia moderna

## ⚡ Configuração Rápida

### 1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/notes-app.git
cd notes-app
```

### 2. Configure o Firebase
1. Acesse o [Console do Firebase](https://firebase.google.com/)
2. Crie um novo projeto
3. Ative o Firestore Database
4. Vá em Configurações do Projeto > Geral > Seus Apps
5. Clique em "Adicionar app" e escolha Web
6. Copie as configurações do Firebase

### 3. Configure as variáveis de ambiente
Configure as seguintes variáveis de ambiente no seu ambiente de hospedagem:
```
FIREBASE_API_KEY=sua_api_key
FIREBASE_AUTH_DOMAIN=seu_projeto.firebaseapp.com
FIREBASE_PROJECT_ID=seu_projeto_id
FIREBASE_STORAGE_BUCKET=seu_projeto.appspot.com
FIREBASE_MESSAGING_SENDER_ID=seu_sender_id
FIREBASE_APP_ID=seu_app_id
```

### 4. Execute a aplicação
```bash
# Usando Python
python -m http.server 5000

# Usando Node.js
npx serve . -p 5000

# Ou simplesmente abra o index.html no navegador
```

## 📖 Como Usar

1. **Criar uma nota**: Preencha o título e conteúdo, depois clique em "Adicionar Nota"
2. **Editar uma nota**: Clique no ícone de edição ao lado da nota
3. **Deletar uma nota**: Clique no ícone de lixeira e confirme a exclusão
4. **Visualizar notas**: Todas as notas são exibidas automaticamente em tempo real

## 🏗️ Arquitetura

### Frontend
- **Aplicação de arquivo único**: Todo o código HTML, CSS e JavaScript em um arquivo
- **JavaScript Vanilla com módulos ES6**: Uso de recursos modernos do JavaScript
- **Tailwind CSS**: Framework CSS utilitário carregado via CDN
- **Atualizações de UI em tempo real**: Sincronização ao vivo com o Firestore

### Gerenciamento de Dados
- **Firebase Firestore**: Banco de dados NoSQL em nuvem
- **Armazenamento baseado em documentos**: Cada nota como um documento separado
- **Queries ordenadas**: Notas recuperadas em ordem cronológica
- **Atualizações otimistas**: UI atualiza imediatamente durante sincronização

## 🔧 Funcionalidades Técnicas

- **Validação de formulários**: Verificação de campos obrigatórios
- **Tratamento de erros**: Mensagens de erro amigáveis ao usuário
- **Estados de carregamento**: Feedback visual durante operações
- **Sanitização de HTML**: Proteção contra XSS
- **Textarea auto-redimensionável**: Experiência de escrita melhorada
- **Design responsivo**: Funciona em desktop e mobile

## 📱 Compatibilidade

- ✅ Chrome/Chromium
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🙏 Agradecimentos

- [Tailwind CSS](https://tailwindcss.com/) pelo framework CSS
- [Firebase](https://firebase.google.com/) pelo backend em tempo real
- [Google Fonts](https://fonts.google.com/) pela fonte Inter
- [Heroicons](https://heroicons.com/) pelos ícones SVG

---

Construído com ❤️ usando JavaScript Vanilla, Tailwind CSS e Firebase