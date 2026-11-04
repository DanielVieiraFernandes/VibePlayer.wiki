# Instalação

> **Atenção:** a versão publicada hoje, **v0.1.0**, é só a base inicial do app, sem biblioteca de cursos e sem reprodução de vídeo. Veja [[Home]]. Os passos abaixo valem para ela e para as próximas versões, mas o que diz respeito ao VLC só passa a valer na próxima versão publicada.

O VibePlayer não tem instalador: você baixa um arquivo compactado, extrai e abre o programa. Não é preciso instalar mais nada para o app rodar, exceto o VLC no Linux.

## 1. Baixe o pacote do seu sistema

Abra a página de [Releases](https://github.com/DanielVieiraFernandes/VibePlayer/releases) e, na versão mais recente, baixe o arquivo do seu computador. Na v0.1.0, os arquivos são estes (o número muda em cada versão):

| Sistema | Arquivo |
|---|---|
| Windows | `VibePlayer-0.1.0-win-x64.zip` |
| macOS com chip Apple (M1 ou mais novo) | `VibePlayer-0.1.0-osx-arm64.tar.gz` |
| macOS com processador Intel | `VibePlayer-0.1.0-osx-x64.tar.gz` |
| Linux | `VibePlayer-0.1.0-linux-x64.tar.gz` |

Para saber qual é o seu Mac: menu Apple → **Sobre Este Mac**. Se aparecer "Chip", é Apple; se aparecer "Processador" com Intel, é Intel.

## 2. Extraia e abra

Extraia o arquivo baixado. Vai surgir uma pasta `VibePlayer`, com o programa `VibePlayer` dentro (no Windows, `VibePlayer.exe`). Abra esse programa.

Guarde a pasta inteira no lugar que preferir. O programa precisa dos outros arquivos que estão com ele, então não mova só o executável.

## 3. Libere a primeira abertura

Os arquivos do VibePlayer ainda não são assinados digitalmente. Por isso, o sistema mostra um aviso na primeira abertura.

**Windows:** aparece "O Windows protegeu o computador". Clique em **Mais informações → Executar assim mesmo**.

**macOS:** o sistema pede liberação em **Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim**.

## Linux: instale o VLC

No Windows e no macOS, o que o app precisa para tocar vídeos vem dentro do pacote. No Linux, não: o app usa o VLC instalado no seu sistema.

Instale pelo gerenciador de pacotes da sua distribuição. No Ubuntu e no Debian, por exemplo:

```bash
sudo apt install vlc
```

Sem o VLC, o app abre normalmente e a biblioteca funciona, mas a área do vídeo mostra a mensagem "O VLC não está instalado". Depois de instalar, abra o app de novo.

## Atualizar para uma versão nova

O app ainda não se atualiza sozinho. Baixe o pacote da versão nova, extraia e use a pasta nova no lugar da antiga. Seus cursos, seu progresso e suas preferências não ficam nessa pasta, então continuam lá (veja [[FAQ]]).

## Desinstalar

Basta apagar a pasta do programa. Para apagar também seus dados no app, veja [como zerar o app](FAQ#como-zerar-o-app).
