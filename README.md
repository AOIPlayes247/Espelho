# StarControl

Controle o Windows pelo celular (WebRTC + PeerJS), 100% pela web.

## Estrutura do repositório
```
index.html        site completo (HTML, CSS e JS)
manifest.json     Web App (instalar no celular)
sw.js             service worker (cache)
assets/           logo, favicon e ícones do app
```

## Publicar no GitHub Pages
1. Envie TODOS os arquivos e a pasta `assets/` para a raiz do repositório (mantenha a pasta assets).
2. Settings -> Pages -> Source: Deploy from a branch -> Branch: main, pasta / (root) -> Save.
3. Abra https://SEU-USUARIO.github.io/NOME-DO-REPO/ (leva cerca de 1 minuto).

## Usar
- PC: no site, clique em "Baixar Launcher para PC" (gera agent.py + INICIAR-PC.bat). Deixe na mesma pasta, instale o Python (marque "Add Python to PATH") e dê dois cliques no INICIAR-PC.bat. O painel abre em http://localhost:8766.
- No painel do PC: escolha a qualidade, anote o código e clique em "Iniciar Transmissão de Tela".
- Celular: abra o site (ou escaneie o QR), conecte com o código e toque em "Instalar Web App no Celular" se quiser o atalho. No PC, clique OK em "Permitir que um dispositivo controle este PC?".

## Controles do celular
- Aba "Tela ao Vivo": botões estilo PojavLauncher sobre a tela. "✏️ Controles" edita (arrastar, tocar para editar tecla/combo de até 4 teclas, modo segurar/alternar, tamanho, transparência), exporta e importa layouts .json.
- Aba "Mouse": escolha entre mouse flutuante (botões esquerdo/direito e bolinha de rolagem), arrastar e tocar, ou trackpad.

## Segurança
- Código de pareamento de 8 caracteres (≈40 bits), gerado com crypto.getRandomValues, de uso único: ao desconectar ou revogar, um código novo é criado. Expira em 10 minutos se não for usado.
- Aprovação manual no PC (mostra o dispositivo), 1 controlador por vez, bloqueio de 60 s após 3 recusas.
- Agente: só aceita o painel local (http://localhost:8766) com token secreto aleatório a cada execução, limites de tamanho e de taxa de comandos, lista fixa de apps, sem shell.
- Pausa de emergência no PC: Ctrl+Alt+F12 bloqueia/libera o controle remoto. Fechar a janela preta encerra tudo.
- O vídeo/áudio e os comandos vão por WebRTC (criptografado). Só o pareamento passa pelo servidor público do PeerJS.
- Opcional: hospedar peerjs e qrcode-generator na pasta assets/ ou adicionar integrity (SRI) nas tags de script do index.html, para não depender do CDN.

## Somente rede local
- O WebRTC é configurado sem servidores STUN/TURN: só candidatos da rede local são usados, então um aparelho em outra internet não consegue abrir a conexão.
- Além disso, o PC confere o endereço do aparelho e recusa qualquer um que não seja da rede local (IP privado/link-local ou .local).
- Cada pessoa usa o site com o próprio PC, na própria rede. O pareamento (troca do código) ainda usa o servidor público do PeerJS, então PC e celular precisam de internet nesse momento.
- Não funciona com VPN, redes com isolamento de clientes (Wi-Fi de visitantes) ou redes que bloqueiam mDNS.

## Menu do celular
- Botão ☰ no canto superior direito: Joystick, Som, modo do mouse, Teclado, Controles, Mouse (sensibilidade), Apps e atalhos, Configurações (FPS, ping, CPU, GPU, buffer, Mbps no canto superior esquerdo) e Créditos.
- Criado por AOIofc1 — https://www.youtube.com/@AOIofc1

## StarMonitor (segundo monitor)
- O card "StarMonitor" baixa `downloads/StarMonitor.zip` (projeto separado: celular como segundo monitor na rede local). Envie a pasta `downloads/` junto com o site.

## Segundo monitor integrado
- Instale o Virtual Display Driver, estenda a tela para o monitor virtual e clique em "Iniciar Transmissão de Tela" escolhendo a Tela inteira desse monitor.
- O agente lista os monitores e o painel escolhe sozinho o "Monitor controlado" (pela proporção da tela). Se houver ambiguidade, escolha na lista.
- O toque do celular passa a mover o mouse só nesse monitor.

## App instalável no Windows
- `downloads/StarControl-Instalador-Kit.zip`: kit para criar `StarControl-PC.exe` (PyInstaller) e o instalador `StarControl-Setup.exe` (Inno Setup). Veja o LEIA-ME.txt dentro do kit.

## Controlar o celular pelo PC (modo inverso)
- No painel do PC, escolha o modo "Controlar o celular pelo PC". O agente usa o scrcpy (https://github.com/Genymobile/scrcpy) por cabo USB ou depuração sem fio (Android 11+): a tela do celular abre numa janela do PC, o mouse e o teclado controlam o celular e o áudio do celular toca no PC.
- O navegador do celular não consegue compartilhar a tela (o Chrome do Android não tem getDisplayMedia), por isso este modo usa o scrcpy.
