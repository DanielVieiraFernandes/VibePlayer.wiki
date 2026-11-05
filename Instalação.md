# Instalação

> **Atenção:** os instaladores chegam na próxima versão publicada. Enquanto a versão mais recente em [Releases](https://github.com/DanielVieiraFernandes/VibePlayer/releases) não trouxer esses arquivos, siga [Versão portátil](#versão-portátil).

## Requisitos

Estes números são **sugestões**: ainda não foram testados em um computador fraco.

| Para | Sugestão |
|---|---|
| Só assistir às aulas | 4 GB de memória RAM |
| Transcrever aulas | 8 GB de memória RAM e processador com 4 núcleos |
| Espaço em disco | 330 MB para o app e 190 MB para o modelo de transcrição |

O modelo só é baixado se você usar a transcrição. Veja [[Transcrição]].

## Qual arquivo baixar

Abra a página de [Releases](https://github.com/DanielVieiraFernandes/VibePlayer/releases) e, na versão mais recente, baixe o arquivo do seu computador. No nome do arquivo, `X.Y.Z` é o número da versão:

| Sistema | Arquivo |
|---|---|
| Windows | `VibePlayer-X.Y.Z-win-x64-setup.exe` |
| macOS com chip Apple (M1 ou mais novo) | `VibePlayer-X.Y.Z-osx-arm64.dmg` |
| macOS com processador Intel | `VibePlayer-X.Y.Z-osx-x64.dmg` |
| Ubuntu, Debian e derivados | `VibePlayer-X.Y.Z-linux-x64.deb` |
| Outras distribuições Linux | `VibePlayer-X.Y.Z-linux-x64.tar.gz` (veja [Versão portátil](#versão-portátil)) |

Para saber qual é o seu Mac: menu Apple → **Sobre Este Mac**. Se aparecer "Chip", é Apple; se aparecer "Processador" com Intel, é Intel.

## Windows

### Instalar

1. Abra o arquivo `.exe` que você baixou.
2. Se aparecer "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**. O aviso aparece porque os arquivos ainda não são assinados digitalmente.
3. Aceite a licença e siga o assistente.

O instalador não pede senha de administrador. O app fica em `%LOCALAPPDATA%\Programs\VibePlayer`, só para o seu usuário, e aparece no menu Iniciar. O atalho na área de trabalho é opcional.

Se o Windows bloquear o programa sem oferecer **Executar assim mesmo**, a causa provável é o **Controle Inteligente de Aplicativos** (Smart App Control). Com ele ligado, o Windows 11 bloqueia programas sem assinatura, e a única saída é desligar o recurso em **Segurança do Windows → Controle de aplicativos e do navegador**. Desligar diminui a proteção do computador para todos os programas, então a decisão é sua.

### Atualizar

Baixe o instalador da versão nova e abra-o. Ele usa a mesma pasta, fecha o VibePlayer se estiver aberto e mantém seus cursos e seu progresso.

Instalar uma versão mais antiga por cima de uma mais nova é recusado, porque seus dados já foram atualizados. Se precisar voltar de versão, desinstale antes e restaure um backup compatível (veja [[FAQ]]).

### Desinstalar

Feche o VibePlayer e vá em **Configurações → Aplicativos → Aplicativos instalados**, escolha **VibePlayer** e clique em **Desinstalar**.

O desinstalador pergunta se deve apagar também seus dados:
- **Não** (padrão): remove só o programa. Se instalar de novo, tudo volta.
- **Sim:** apaga a biblioteca, o progresso, as transcrições, os backups e os modelos baixados. Não dá para desfazer.

Seus vídeos nunca são tocados.

### Se você usava o `.zip`

Instale normalmente e apague a pasta antiga. Seus dados não ficam nela, então continuam lá.

## macOS

### Instalar

1. Abra o arquivo `.dmg`.
2. Arraste **VibePlayer** para a pasta **Aplicativos**.
3. Abra o VibePlayer em Aplicativos. O macOS vai bloquear a primeira abertura, porque o app ainda não é assinado pela Apple.
4. Vá em **Ajustes do Sistema → Privacidade e Segurança**, role até o fim e clique em **Abrir Mesmo Assim**. Confirme com sua senha.

Esse caminho é necessário de novo a cada versão.

Se o macOS disser que o app está **danificado**, ele não está: é a marca de quarentena que o sistema põe em arquivos baixados. Com o app já em Aplicativos, remova a marca no Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/VibePlayer.app
```

Esse comando desliga a verificação do macOS para o app, então só use em arquivos baixados da página oficial de Releases.

### Atualizar

Abra o `.dmg` da versão nova e arraste o VibePlayer para Aplicativos, escolhendo **Substituir**. Depois, libere a abertura como na instalação.

### Desinstalar

Arraste o VibePlayer de Aplicativos para a Lixeira. Seus dados ficam guardados; para apagá-los também, veja [como zerar o app](FAQ#como-zerar-o-app).

### Bibliotecas de terceiros

O VLC está em `VibePlayer.app/Contents/MacOS/libvlc`, e a licença dele (LGPL) permite trocá-lo por uma versão modificada. Depois de trocar, assine o app de novo:

```bash
codesign --force --deep --sign - /Applications/VibePlayer.app
```

## Ubuntu, Debian e derivados

### Instalar

No terminal, na pasta do arquivo:

```bash
sudo apt install ./VibePlayer-X.Y.Z-linux-x64.deb
```

O `./` é necessário. O `apt` instala o VLC junto, e o app aparece no menu de aplicativos. Também dá para abrir com o comando `vibeplayer`.

### Atualizar

Instale o `.deb` da versão nova com o mesmo comando. O app ainda não se atualiza sozinho.

### Desinstalar

```bash
sudo apt remove vibeplayer
```

Seus dados continuam guardados; para apagá-los também, veja [como zerar o app](FAQ#como-zerar-o-app). O VLC fica instalado, porque outros programas podem usá-lo.

## Versão portátil

São os arquivos `.zip` (Windows) e `.tar.gz` (macOS e Linux): não instalam nada. É o caminho para distribuições Linux sem `.deb`, ou para quem prefere não instalar.

Extraia o arquivo. Vai surgir uma pasta `VibePlayer`, com o programa `VibePlayer` dentro (no Windows, `VibePlayer.exe`). Abra esse programa. Os avisos de segurança são os mesmos do Windows e do macOS descritos acima.

Guarde a pasta inteira no lugar que preferir. O programa precisa dos outros arquivos que estão com ele, então não mova só o executável.

**No Linux, instale o VLC e o pacote de desenvolvimento dele** pelo gerenciador de pacotes da sua distribuição. O app procura uma biblioteca que só esse segundo pacote cria. No Ubuntu e no Debian:

```bash
sudo apt install vlc libvlc-dev
```

Sem o VLC, o app abre normalmente e a biblioteca funciona, mas a área do vídeo mostra a mensagem "O VLC não está instalado" e não é possível transcrever vídeos. Legendas ao lado do vídeo funcionam mesmo assim. Depois de instalar, abra o app de novo.

Para **atualizar**, baixe a versão nova, extraia e use a pasta nova no lugar da antiga. Para **desinstalar**, apague a pasta. Seus cursos, seu progresso e suas preferências não ficam nela (veja [[FAQ]]).
