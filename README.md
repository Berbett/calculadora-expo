# 📱 Calculadora — React Native + Expo

<div align="center">

![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native Paper](https://img.shields.io/badge/RN_Paper-6200EE?style=for-the-badge&logo=material-design&logoColor=white)

App de calculadora simples desenvolvido com **React Native**, **Expo** e **React Native Paper**.

</div>


##  Pré-requisitos

Antes de começar, certifique-se de ter instalado na sua máquina:

- [Node.js](https://nodejs.org/) — versão **18 ou superior**
- [Git](https://git-scm.com/)
- **Expo Go** no celular → [Android](https://play.google.com/store/apps/details?id=host.exp.exponent) | [iOS](https://apps.apple.com/app/expo-go/id982107779)

>  Para verificar se o Node está instalado, rode `node -v` no terminal.

---

##  Como rodar o projeto

### 1. Clone o repositório

Abra o terminal (Git Bash, VS Code ou qualquer outro) e rode:

```bash
git clone https://github.com/SEU_USUARIO/calculadora-expo.git
```

### 2. Entre na pasta do projeto

```bash
cd calculadora-expo
```

### 3. Instale as dependências

```bash
npm install
```

> ⏳ Aguarde o npm baixar todos os pacotes. Pode levar alguns minutos na primeira vez.

### 4. Inicie o servidor de desenvolvimento

```bash
npx expo start
```

Um **QR Code** aparecerá no terminal.

### 5. Abra no celular

| Sistema | Como abrir |
|---|---|
| **Android** | Abra o app **Expo Go** → toque em "Scan QR Code" |
| **iOS** | Abra a **câmera nativa** e aponte para o QR Code |

>  O celular e o computador precisam estar na **mesma rede Wi-Fi**.

---

##  Estrutura do projeto

```
calculadora-expo/
├── App.js              # Componente principal — lógica + interface
├── app.json            # Configurações do Expo
├── package.json        # Dependências do projeto
├── babel.config.js     # Configuração do transpilador
├── .gitignore          # Arquivos ignorados pelo Git
└── assets/             # Ícones e splash screen
```

---

##  Conceitos aplicados

| Conceito | Onde é usado |
|---|---|
| `useState` | Gerencia display, operador e valores |
| `PaperProvider` | Envolve o app com o tema do Paper |
| `Button` (Paper) | Todos os botões da calculadora |
| `SafeAreaView` | Adaptação a notch e barra de status |
| `StyleSheet` | Estilização nativa e organizada |

---

##  Problemas comuns

**`npm install` deu erro de permissão**
```bash
# No Mac/Linux, tente:
sudo npm install
```

**QR Code não funciona**
- Confirme que celular e PC estão na mesma rede Wi-Fi
- Tente pressionar `w` no terminal para abrir no navegador como alternativa

**Expo Go não reconhece o projeto**
```bash
# Limpe o cache e reinicie:
npx expo start --clear
```

**Dependências desatualizadas / conflito de versão**
```bash
npm install --legacy-peer-deps
```

---

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos.

---

<div align="center">
  Feito com  para a disciplina de <strong>Desenvolvimento Mobile</strong>
</div>
