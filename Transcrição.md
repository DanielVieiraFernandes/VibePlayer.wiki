# Transcrição

> **Atenção:** esta função entra na **v0.2.0**. Confira em [Releases](https://github.com/DanielVieiraFernandes/VibePlayer/releases) se ela já está disponível.

O VibePlayer transforma a fala da aula em texto, com o tempo de cada trecho. Tudo acontece no seu computador: depois de baixar o modelo uma vez, a transcrição funciona sem internet, e nada da aula é enviado.

A transcrição só roda quando você pede.

## Como transcrever

**Uma aula:** abra a aula, vá para a aba **Transcrição** e clique em **Transcrever esta aula**. Também dá para usar **Transcrever** no menu **⋯** da aula.

**Um curso inteiro:** no menu **⋯** do curso, escolha **Transcrever curso**.

Antes de começar, você pode escolher o **Idioma da aula**: Detectar o idioma, Português, Inglês ou Espanhol.

O app transcreve uma aula por vez, em segundo plano, e as demais ficam **Na fila**. A aula aberta passa para a frente da fila. Enquanto isso, a aba mostra a etapa e o andamento, com o botão **Cancelar**.

Se você fechar o app, a fila continua na próxima abertura.

## Usando o texto

Com a transcrição pronta, a aba mostra o texto com os tempos. **Clique em um tempo** para levar o vídeo àquele ponto.

A transcrição fica salva. Você não precisa repetir o trabalho se mover a pasta do curso ou se o mesmo vídeo aparecer em outro curso. Se o vídeo mudar, a aula volta a ficar sem transcrição.

## Primeiro uso: baixar o modelo

Na primeira transcrição, o app pede confirmação e baixa o modelo uma vez. O modelo é o arquivo que faz o reconhecimento da fala.

| Modelo | Download | Para quem |
|---|---|---|
| **Equilibrado** (recomendado) | 190 MB | A maioria dos casos |
| **Mais preciso** | 574 MB | Quem aceita esperar bem mais |

Se a conexão cair, tente de novo: o download continua de onde parou. Sua escolha fica salva, e por enquanto não há uma tela para trocar de modelo depois.

## Quanto tempo leva

Medido em um computador com Ryzen 7 5700G, com aulas reais e o modelo Equilibrado:

| Como o computador processa | 1 hora de aula leva cerca de |
|---|---|
| Placa de vídeo integrada (GPU) | 6 minutos |
| Só o processador (CPU) | 9 minutos |

Computadores mais fracos levam mais. O modelo Mais preciso também.

O app usa a placa de vídeo sozinho quando dá. Se ela falhar, ele tenta de novo pelo processador e continua assim dali em diante. Não é preciso configurar nada.

## Quanta memória usa

Com o modelo Equilibrado, cerca de 750 MB, mais 350 MB por hora de aula. Uma aula de 3 horas usa cerca de 1,8 GB. Essa memória é liberada ao terminar.

## Legendas ao lado do vídeo

Se o curso já traz legendas, o app usa esse texto no lugar da transcrição, sem baixar modelo e sem esperar. O arquivo precisa estar na mesma pasta do vídeo, com o mesmo nome:

| Vídeo | Legendas aceitas |
|---|---|
| `aula.mp4` | `aula.srt`, `aula.vtt`, `aula.pt.srt`, `aula.pt-BR.vtt` |

Se houver mais de uma, o app prefere a de português. Ela vale assim que você abre a aula, e a aba mostra "Origem: legenda ao lado do vídeo".

Prefere a transcrição do app? Clique em **Transcrever com o Whisper**.

A legenda serve de texto da aula. Ela ainda **não** aparece sobre o vídeo.

## Linux

Para transcrever vídeos, o app precisa do VLC do sistema (veja [[Instalação]]). Sem ele, a aba mostra "VLC necessário". As legendas ao lado do vídeo funcionam mesmo sem o VLC.

Em algumas distribuições, como o Arch, o VLC pode não trazer um componente de áudio que o app usa. Nesse caso, os tempos continuam quase certos, mas a qualidade do texto pode cair.

## Limites

- **Faixa de áudio:** o app usa a primeira faixa do vídeo. Ainda não dá para escolher outra.
- **Aula interrompida:** se você cancelar ou fechar o app no meio, a aula recomeça do início.
- **Tempos adiantados:** se o áudio começa depois do vídeo e o arquivo não preenche esse intervalo, os tempos saem adiantados nessa mesma medida.
- **Assistir enquanto transcreve:** ainda não foi medido. Sem placa de vídeo, a reprodução pode engasgar.
- **Sistemas:** os testes com aulas reais foram feitos só no Windows. No macOS e no Linux, a transcrição ainda não foi verificada de verdade.

## Quando algo dá errado

| O que aparece | O que significa |
|---|---|
| Aula sem áudio | O vídeo não tem faixa de áudio para transcrever. |
| Não foi possível transcrever | A transcrição falhou nessa aula. Clique em **Tentar de novo**. O app continua aberto, e a fila segue para a próxima aula. |
| Não foi possível baixar o modelo | Verifique a conexão e o espaço livre no disco e tente de novo. |
