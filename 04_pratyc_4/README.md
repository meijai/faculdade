# 🦖 Dino Jump Interativo (Projeto Comunitário)

Projeto de extensão universitária desenvolvido em **C# (.NET 8 Windows Forms)** com **Visão Computacional (OpenCvSharp4)**. O jogo recria a clássica mecânica do dinossauro, permitindo que os participantes joguem usando o movimento do corpo (pulando em frente à câmera) ou pelo teclado.

---

## 📋 Sumário
1. [Sobre o Projeto](#-sobre-o-projeto)
2. [Pré-requisitos](#-pré-requisitos)
3. [Como Instalar e Executar (Passo a Passo)](#-como-instalar-e-executar-passo-a-passo)
4. [Tutorial de Uso e Como Jogar](#-tutorial-de-uso-e-como-jogar)
5. [Conexão da Câmera (Webcam ou Celular)](#-conexão-da-câmera-webcam-ou-celular)
6. [Privacidade e LGPD](#-privacidade-e-lgpd)
7. [Estrutura do Repositório](#-estrutura-do-repositório)

---

## 🎯 Sobre o Projeto

O **Dino Jump Comunitário** foi concebido para eventos de extensão, feiras de ciências e estandes comunitários. Seu objetivo é engajar o público de todas as idades de forma acessível e interativa, unindo computação gráfica, visão computacional e gamificação.


---

## 💻 Pré-requisitos

Para compilar e executar o código fonte na sua máquina:

1. **Sistema Operacional:** Windows 10 ou Windows 11 (64 bits).
2. **.NET 8.0 SDK:** [Baixar .NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).
3. **Câmera:** Celular na mesma rede Wi-Fi.
4. *(Opcional)* **Visual Studio 2022** ou **Visual Studio Code** com extensão C# Dev Kit.

---

## 🚀 Como Instalar e Executar (Passo a Passo)

### Opção 1: Pelo Terminal / Linha de Comando (Recomendado)

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/meijai/faculdade.git
   cd faculdade/04_pratyc_4/DinoJumpComunitario
   ```

2. **Restaure as dependências do projeto:**
   ```bash
   dotnet restore
   ```

3. **Execute o programa:**
   ```bash
   dotnet run
   ```

---

### Opção 2: Pelo Visual Studio

1. Abra a pasta `04_pratyc_4/DinoJumpComunitario` ou o arquivo `DinoJumpComunitario.csproj` no Visual Studio.
2. Aguarde a restauração dos pacotes NuGet (OpenCvSharp4).
3. Pressione `F5` ou clique no botão verde **Iniciar (DinoJumpComunitario)**.

---

## 🎮 Tutorial de Uso e Como Jogar

1. **Seleção de Câmera:**
   - Ao iniciar, pressione a tecla **`D`** (ou clique no painel da câmera no canto superior direito) para abrir a janela de configuração do **DroidCam (Wi-Fi)**:
     - **Câmera Wi-Fi (Celular):** Informe o **WiFi IP** e a **Porta** (padrão `4747`) exibidos no app e clique em **Conectar e Jogar**.
   - Se preferir testar sem câmera, basta jogar diretamente pelo teclado.

2. **Iniciando a Partida:**
   - Na tela inicial, pressione **ESPAÇO**, **Seta para Cima** (`↑`) ou dê um pulo na frente da câmera para iniciar a corrida.

3. **Controles durante o Jogo:**
   - **Pulo Físico:** Pule ou levante os braços na frente da câmera.
   - **Teclado:** Barra de **Espaço** ou **Seta para Cima** (`↑`).
   - **Reiniciar:** Tecla **`R`** a qualquer momento (ou **Espaço** / pulo após Game Over).
   - **Configurar Câmera (Wi-Fi):** Tecla **`D`** ou clique no painel da câmera.
   - **Ajustar Sensibilidade:** Teclas **`+`** e **`-`** (ou controle deslizante na janela de configuração).
   - **Ocultar / Exibir Câmera:** Tecla **`V`**.
   - **Tela Cheia:** Tecla **`F11`**.

4. **Painel de Calibração (Câmera):**
   - No canto superior direito da tela, você visualiza o feed da câmera, a zona de detecção (ROI) e a barra de nível de movimento em tempo real.
   - Ajuste a **Sensibilidade** com **`+`** / **`-`** caso o ambiente tenha pouca luz ou excesso de movimento ao fundo.

---

## 📱 Conexão da Câmera (Webcam ou Celular)

1. Instale um aplicativo gratuito de câmera IP no celular, como **DroidCam** (disponível na Google Play Store e Apple App Store).
2. Conecte o celular e o computador na **mesma rede Wi-Fi**.
3. Abra o app no celular e anote o **WiFi IP** e a **Porta** exibidos (exemplo: IP `192.168.0.15`, Porta `4747`).
4. No Dino Jump, pressione **`D`**, preencha o IP e a Porta, clique em **Testar IP** (opcional) e depois em **Conectar e Jogar**.

---

## 🔒 Privacidade e LGPD

- **Sem gravação de vídeo/áudio:** O fluxo da câmera é processado frame a frame exclusivamente na memória RAM e descartado de imediato. Nenhuma imagem é salva no computador.
- **Sem armazenamento de dados pessoais:** Nenhum nome, documento ou identificação é solicitado aos usuários.
- **Sessão Volátil:** Ao fechar a aplicação, todos os dados da rodada e pontuações são limpos automaticamente.

---

## 📁 Estrutura do Repositório

```text
faculdade/04_pratyc_4/
├── DinoJumpComunitario/            # Código-fonte da aplicação C#
│   ├── DinoJumpComunitario.csproj  # Configuração do projeto e dependências NuGet
│   ├── Program.cs                  # Ponto de entrada e tratamento global de erros
│   ├── Form1.cs                    # Lógica do jogo, física, renderização e OpenCV
│   ├── Form1.Designer.cs           # Componentes da interface Windows Forms
│   └── CameraSelectionForm.cs      # Diálogo para configuração do DroidCam (Wi-Fi)
├── Documentos/                     # Documentação acadêmica do projeto
│   ├── planejamento_projeto.docx   # Planejamento das etapas
│   ├── relatorio_pratic_iv.docx    # Relatório acadêmico da Prática IV
│   └── roteiro_do_projeto_...md    # Roteiro detalhado da ação comunitária
├── apresentacao.html               # Apresentação interativa do projeto (HTML)
└── README.md                       # Tutorial de uso e instruções de instalação
```

---

## 👨‍💻 Autores
Desenvolvido como parte do projeto de extensão universitária **Prática IV**.
