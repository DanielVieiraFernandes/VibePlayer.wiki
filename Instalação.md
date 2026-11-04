# Instalação

> **Atenção:** a **v0.1.0** é só a base inicial do app, sem biblioteca de cursos, reprodução de vídeo ou transcrição. Para usar o que esta wiki descreve, baixe a **v0.2.0** ou mais nova. Veja [[Home]].

O VibePlayer não tem instalador: você baixa um arquivo compactado, extrai e abre o programa. Não é preciso instalar mais nada para o app rodar, exceto o VLC no Linux.

## Requisitos

Estes números são **sugestões**: ainda não foram testados em um computador fraco.

| Para | Sugestão |
|---|---|
| Só assistir às aulas | 4 GB de memória RAM |
| Transcrever aulas | 8 GB de memória RAM e processador com 4 núcleos |
| Espaço em disco | 330 MB para o app e 190 MB para o modelo de transcrição |

O modelo só é baixado se você usar a transcrição. Veja [[Transcrição]].

## 1. Baixe o pacote do seu sistema

Abra a página de [Releases](https://github.com/DanielVieiraFernandes/VibePlayer/releases) e, na versão mais recente, baixe o arquivo do seu computador. No nome do arquivo, `X.Y.Z` é o número da versão:

| Sistema | Arquivo |
|---|---|
| Windows | `VibePlayer-X.Y.Z-win-x64.zip` |
| macOS com chip Apple (M1 ou mais novo) | `VibePlayer-X.Y.Z-osx-arm64.tar.gz` |
| macOS com processador Intel | `VibePlayer-X.Y.Z-osx-x64.tar.gz` |
| Linux | `VibePlayer-X.Y.Z-linux-x64.tar.gz` |

Para saber qual é o seu Mac: menu Apple → **Sobre Este Mac**. Se aparecer "Chip", é Apple; se aparecer "Processador" com Intel, é Intel.

## 2. Extraia e abra

Extraia o arquivo baixado. Vai surgir uma pasta `VibePlayer`, com o programa `VibePlayer` dentro (no Windows, `VibePlayer.exe`). Abra esse programa.

Guarde a pasta inteira no lugar que preferir. O programa precisa dos outros arquivos que estão com ele, então não mova só o executável.

## 3. Libere a primeira abertura

Os arquivos do VibePlayer ainda não são assinados digitalmente. Por isso, o sistema mostra um aviso na primeira abertura.

**Windows:** aparece "O Windows protegeu o computador". Clique em **Mais informações → Executar assim mesmo**.

**macOS:** o sistema pede liberação em **Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim**.

## Linux: instale o VLC

No Windows e no macOS, o que o app precisa para tocar e transcrever vídeos vem dentro do pacote. No Linux, não: o app usa o VLC instalado no seu sistema para as duas coisas.

Instale pelo gerenciador de pacotes da sua distribuição. No Ubuntu e no Debian, por exemplo:

```bash
sudo apt install vlc
```

Sem o VLC, o app abre normalmente e a biblioteca funciona, mas a área do vídeo mostra a mensagem "O VLC não está instalado" e não é possível transcrever vídeos. Legendas ao lado do vídeo funcionam mesmo assim. Depois de instalar, abra o app de novo.

## Atualizar para uma versão nova

O app ainda não se atualiza sozinho. Baixe o pacote da versão nova, extraia e use a pasta nova no lugar da antiga. Seus cursos, seu progresso e suas preferências não ficam nessa pasta, então continuam lá (veja [[FAQ]]).

## Desinstalar

Basta apagar a pasta do programa. Para apagar também seus dados no app, veja [como zerar o app](FAQ#como-zerar-o-app).
