# Shift Engineer for FH6

Unofficial telemetry overlay for Forza Horizon 6 on Windows. Free.

*Overlay de telemetria não oficial para o Forza Horizon 6 no Windows. Grátis. [Instruções em português mais abaixo](#português).*

Shift Engineer is a fan project. It is not made, endorsed by or affiliated with Microsoft, Xbox, Turn 10 Studios or Playground Games. Forza and Forza Horizon are trademarks of Microsoft.

## English

### What it does

- Shows gear, speed, RPM, tyres, slip and G-forces over the game.
- Learns the best shift points of each car while you drive, and tells you when to shift with lights and sounds.
- Optional: learns where you brake and warns you just before. This is experimental and off by default.

It only reads the telemetry that the game itself sends (Data Out). It does not change the game or its files, and it sends nothing over the internet.

### What you need

- 64-bit Windows. So far it has only been tested on Windows 11.
- Forza Horizon 6 on the same PC. So far it has only been tested with the Xbox app version.

You do not need to install .NET or SimHub. The app is in English and shows speed in km/h.

### Install

1. Extract the zip to a folder of your own, such as `Documents\ShiftEngineer`.
2. In the game, go to **Settings > HUD and Gameplay** and set:
   - Data Out: **On**
   - Data Out IP address: `127.0.0.1`
   - Data Out IP port: `5300`
3. Set the game to borderless window. In exclusive full screen the overlay may not appear.
4. Open `ShiftEngineer.exe`. The first time, it opens in edit mode with the settings panel.
5. Drive. The panel should say **Receiving data**. Click **Done** to leave edit mode.

### Windows warnings

**"Windows protected your PC".** The app is not digitally signed, because a certificate costs money, so Windows does not know who made it. If you downloaded it from the official page and trust it, choose **More info**, then **Run anyway**. You can first check that the SHA-256 of the zip matches the one on the download page:

`Get-FileHash .\ShiftEngineer-0.1.0-win-x64.zip`

**Smart App Control.** On PCs where this is on, Windows blocks unsigned apps and offers no "Run anyway". The app will not run there. I do not recommend turning that protection off just for this.

**Firewall.** Windows may ask whether to allow network access. The app listens for the game's data on UDP port 5300. With the game on the same PC you can choose **Cancel**.

### Shortcuts

- `Ctrl+Shift+F9`: show or hide
- `Ctrl+Shift+F10`: edit mode and settings
- `Ctrl+Shift+F11`: switch profile (Full or Race)

In edit mode, drag the widgets with the mouse and use the wheel to resize them. To close the app, right-click its icon near the clock and choose **Quit**.

### Problems

- **"Waiting for FH6 data":** check the three Data Out settings and make sure you are driving, not in a menu.
- **"UDP port 5300 is already used by another app":** only one program can use the port. Close the other one (SimHub, for example) and open Shift Engineer again.
- **LEARNING:** normal in a new car. Use full throttle through several gears.
- **The game stutters:** keep **Value refresh** at 15 /s and **Render mode** on CPU.
- **Something else:** include the file `%AppData%\ShiftEngineer\log.txt` when you report it. It may contain folder names from your PC, so read it first.

### Remove

1. Turn off **Start with Forza Horizon**, if it is on.
2. Quit the app and delete its folder.
3. To also delete your settings and what it learned, delete `%AppData%\ShiftEngineer`.

## Português

### O que faz

- Mostra a mudança, a velocidade, as rotações, os pneus, a patinagem e as forças G por cima do jogo.
- Aprende os melhores pontos de mudança de cada carro enquanto conduzes e avisa quando mudar, com luzes e sons.
- Opcional: aprende onde travas e avisa um pouco antes. É experimental e vem desligado.

Só lê a telemetria que o próprio jogo envia (Data Out). Não altera o jogo nem os ficheiros dele, e não envia nada pela internet.

É um projeto de fãs. Não é feito, apoiado nem afiliado à Microsoft, à Xbox, à Turn 10 Studios ou à Playground Games. Forza e Forza Horizon são marcas da Microsoft.

### O que precisas

- Windows de 64 bits. Até agora só foi testado no Windows 11.
- Forza Horizon 6 no mesmo PC. Até agora só foi testado com a versão da app Xbox.

Não precisas de instalar o .NET nem o SimHub. A app está em inglês e mostra a velocidade em km/h.

### Instalar

1. Extrai o zip para uma pasta tua, por exemplo `Documentos\ShiftEngineer`.
2. No jogo, vai às definições, a **HUD and Gameplay** (HUD e jogabilidade), e põe:
   - Data Out: **ligado**
   - Endereço IP do Data Out: `127.0.0.1`
   - Porta IP do Data Out: `5300`
3. Põe o jogo em janela sem margens (borderless). Em ecrã inteiro exclusivo o overlay pode não aparecer.
4. Abre o `ShiftEngineer.exe`. Na primeira vez abre em modo editar, com o painel de definições.
5. Conduz. No painel deve aparecer **Receiving data**. Carrega em **Done** para sair do modo editar.

### Avisos do Windows

**"O Windows protegeu o seu PC".** A app não tem assinatura digital, porque um certificado é pago, e por isso o Windows não sabe quem a fez. Se a descarregaste da página oficial e confias nela, escolhe **Mais informações** e depois **Executar mesmo assim**. Antes disso, podes confirmar que o SHA-256 do zip é igual ao que está na página de descarga:

`Get-FileHash .\ShiftEngineer-0.1.0-win-x64.zip`

**Smart App Control.** Nos PCs em que está ligado, o Windows bloqueia apps sem assinatura e não dá a opção de executar. A app não funciona nesses PCs. Não recomendo desligar essa proteção só por causa disto.

**Firewall.** O Windows pode perguntar se permites o acesso à rede. A app recebe os dados do jogo na porta UDP 5300. Com o jogo no mesmo PC, podes escolher **Cancelar**.

### Atalhos

- `Ctrl+Shift+F9`: mostrar ou esconder
- `Ctrl+Shift+F10`: modo editar e definições
- `Ctrl+Shift+F11`: trocar de perfil (Full ou Race)

No modo editar, arrasta os widgets com o rato e usa a roda para mudar o tamanho. Para fechar a app, clica com o botão direito no ícone ao pé do relógio e escolhe **Quit**.

### Problemas

- **"Waiting for FH6 data":** confirma as três definições do Data Out e que estás a conduzir, não num menu.
- **"UDP port 5300 is already used by another app":** só um programa pode usar a porta. Fecha o outro (o SimHub, por exemplo) e volta a abrir o Shift Engineer.
- **LEARNING:** é normal num carro novo. Acelera a fundo e passa por várias mudanças.
- **O jogo dá soluços:** deixa **Value refresh** em 15 /s e **Render mode** em CPU.
- **Outro problema:** junta o ficheiro `%AppData%\ShiftEngineer\log.txt` quando o reportares. Pode ter nomes de pastas do teu PC, por isso lê-o primeiro.

### Remover

1. Desliga **Start with Forza Horizon**, se estiver ligado.
2. Fecha a app e apaga a pasta dela.
3. Para apagar também as definições e o que foi aprendido, apaga `%AppData%\ShiftEngineer`.

## Credits / Créditos

Made by Hugo. The design and the shift logic come from the author's own SimHub dash.

*Feito pelo Hugo. O desenho e a lógica das mudanças vêm do dash do próprio autor para o SimHub.*

Built with .NET, Avalonia, SkiaSharp, HarfBuzz, ANGLE, NAudio, MicroCom, Tmds.DBus and the Inter font. Their licences are in `THIRD-PARTY-NOTICES.txt`.
