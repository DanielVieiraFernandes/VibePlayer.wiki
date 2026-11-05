# Perguntas frequentes

## Onde ficam meus dados?

Tudo fica em uma pasta do seu usuário, e nada é gravado dentro das pastas dos seus cursos.

| Sistema | Pasta |
|---|---|
| Windows | `%APPDATA%\VibePlayer` |
| macOS | `~/.config/VibePlayer` |
| Linux | `~/.config/VibePlayer` |

Para abrir essa pasta:

- **Windows:** cole `%APPDATA%\VibePlayer` na barra de endereço do Explorador de Arquivos e aperte Enter.
- **macOS:** no Finder, use **Ir → Ir para a Pasta…** e cole `~/.config/VibePlayer`.
- **Linux:** no gerenciador de arquivos, mostre os arquivos ocultos (a pasta `.config` fica escondida) ou digite o caminho direto.

O caminho do Windows é o que já foi testado. Os do macOS e do Linux são os previstos para o app, mas ainda não foram verificados nesses sistemas.

O que há dentro dela:

| Item | O que guarda |
|---|---|
| `vibePlayer.db` | Seus cursos, o progresso das aulas, as transcrições e as preferências |
| `backups/` | Cópias automáticas de `vibePlayer.db` |
| `thumbnails/` | Miniaturas das aulas, que o app gera de novo quando faltam |
| `logs/` | Registros técnicos, úteis para investigar erros (o app mantém os últimos 14 arquivos) |
| `models/` | O modelo baixado para a [[Transcrição]] |

## Como zerar o app?

Isso faz o app voltar a ser como no primeiro uso.

1. Feche o VibePlayer.
2. Apague a pasta `VibePlayer` indicada acima.
3. Abra o app de novo.

Seus vídeos não são afetados, porque ficam em outro lugar. Mas a biblioteca, o progresso, as transcrições, o modelo baixado, as preferências e **os backups** são apagados, já que os backups ficam dentro dessa pasta. Se quiser guardar uma cópia, copie a pasta `backups` para outro lugar antes.

## Como funcionam os backups?

O app faz cópias de segurança sozinho, em `backups/`:

- **Diário:** um por dia, na primeira abertura do dia. O app guarda os 7 mais recentes.
- **De atualização:** um antes de cada atualização do banco de dados, que acontece quando uma versão nova muda o formato dos dados. O app guarda os 3 mais recentes.

Cada cópia é conferida antes de contar como válida. A data e a hora estão no nome do arquivo:

- `vibePlayer-diario-20261102-091512.db` é o backup diário de 02/11/2026, às 09:15:12;
- `vibePlayer-atualizacao-20261102-091510-v0.3.0.db` é o backup feito antes da atualização do banco, na versão 0.3.0.

## Como restaurar um backup?

Por enquanto, a restauração é manual. Você volta para o estado da data do backup e perde o que aconteceu depois dela.

1. Feche o VibePlayer.
2. Abra a [pasta de dados](#onde-ficam-meus-dados).
3. Por segurança, copie `vibePlayer.db` para outro lugar.
4. Se existirem `vibePlayer.db-wal` e `vibePlayer.db-shm`, apague esses dois arquivos. Eles pertencem ao banco atual e não combinam com o backup.
5. Dentro de `backups`, escolha o arquivo com a data desejada e copie-o para a pasta de dados.
6. Apague o `vibePlayer.db` antigo e renomeie a cópia para `vibePlayer.db`.
7. Abra o app.

## Apareceu "Não foi possível atualizar seus dados". E agora?

Essa janela aparece quando o app não consegue atualizar o banco de dados ao abrir. Seus dados são preservados, a mensagem indica o que aconteceu e o app fecha em seguida. Tente abrir de novo ou instale uma versão mais recente.

## Apareceu "O VLC não está instalado". E agora?

Essa mensagem é do Linux: o app usa o VLC do sistema para tocar e transcrever os vídeos. Na aba Transcrição, o aviso aparece como "VLC necessário". Veja como resolver em [[Instalação]].

## Remover um curso apaga meus vídeos?

Não. O curso só sai do app, e nenhum arquivo é apagado do computador. O progresso desse curso, porém, é apagado. Veja [[Adicionando cursos|Adicionando-cursos]].

## Por que uma aula aparece como "Indisponível"?

O arquivo do vídeo não está mais onde o app esperava. Veja [o que significa "Indisponível"](Adicionando-cursos#o-que-significa-indisponível).

## A transcrição envia minhas aulas para a internet?

Não. A transcrição roda no seu computador. A única conexão é o download do modelo, feito uma vez e depois da sua confirmação. Veja [[Transcrição]].

## A janela ficou menor depois de atualizar. Por quê?

A janela agora abre com 1100 × 700. Se o tamanho salvo era o padrão antigo, 1280 × 800, o app passa a usar o novo. Se você tinha escolhido outro tamanho, ele continua valendo.

## Onde está o chat com a IA?

Ainda não existe. O chat, o resumo e os pontos principais estão planejados, sem data. As abas já aparecem no app, mas ainda não fazem nada.

## O botão de configurações não funciona. É um erro?

Não. Ele está desabilitado porque a tela de configurações ainda não existe. O mesmo vale para outros controles com a dica "Disponível em breve".

## Dá para escolher entre tema claro e escuro?

Ainda não. O app acompanha o tema do seu sistema.

## O app se atualiza sozinho?

Ainda não. Veja como atualizar em [[Instalação]].
