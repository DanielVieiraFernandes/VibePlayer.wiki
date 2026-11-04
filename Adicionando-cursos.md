# Adicionando cursos

> **Atenção:** esta função entra na **v0.2.0**. A v0.1.0 não tem biblioteca de cursos. Veja [[Home]].

Tudo acontece na aba **Aulas**, no painel à direita. Seus vídeos continuam onde estão: o app só lê as pastas. Ele não copia, não move e não apaga nenhum arquivo.

Com a biblioteca vazia, a aba mostra os botões **Adicionar pasta de cursos** e **Adicionar vídeos**. Depois do primeiro curso, os dois viram ícones no topo da aba, ao lado de **Atualizar biblioteca**.

## Adicionar uma pasta

1. Clique em **Adicionar pasta de cursos** e escolha a pasta.
2. O app pergunta "Como o VibePlayer deve entender esta pasta?" e mostra duas opções. A que ele acha mais provável vem marcada com **sugerido**, mas a escolha é sua.
3. Confira a prévia. Ela muda conforme a opção marcada e mostra o que será criado.
4. Clique em **Adicionar**.

![Janela que pergunta se a pasta é "Vários cursos" ou "Um curso", com a prévia](https://raw.githubusercontent.com/DanielVieiraFernandes/VibePlayer/develop/docs/screenshots/dialogo-pasta.png)

### "Um curso" ou "Vários cursos"?

**Um curso:** a pasta inteira é um curso só, e cada subpasta vira um módulo.

```
Fotografia Essencial          → curso
├── Boas-vindas.mp4           → aula sem módulo (aparece antes dos módulos)
├── Módulo 1 - Luz            → módulo
│   ├── 1 - Luz natural.mp4   → aula
│   └── 2 - Luz artificial.mp4
└── Módulo 2 - Composição
    └── 1 - Regra dos terços.mp4
```

**Vários cursos:** a pasta guarda vários cursos, e cada subpasta vira um curso.

```
Meus cursos                   → não vira curso
├── Excel do Zero             → curso
│   └── 1 - Planilhas.mp4
└── Fotografia Essencial      → curso
    └── Módulo 1 - Luz        → módulo
        └── 1 - Luz natural.mp4
```

Nessa opção, vídeos soltos direto em "Meus cursos" não pertencem a nenhum curso e ficam de fora. A prévia avisa quando isso acontece.

### Como o app organiza os arquivos

- **Ordem:** aulas, módulos e cursos seguem a numeração do nome, então "2 - …" vem antes de "10 - …". Maiúsculas e acentos não mudam a ordem.
- **Subpastas dentro de módulos:** viram módulos com nome composto, como "Módulo 1 / Parte A".
- **Formatos aceitos:** `.mp4`, `.m4v`, `.mkv`, `.webm`, `.mov`, `.avi`, `.wmv`, `.flv`, `.mpg`, `.mpeg` e `.ts`.
- **O que fica de fora:** arquivos e pastas ocultos ou de sistema (por exemplo `Thumbs.db` e `desktop.ini`), arquivos que não são vídeo, atalhos e links simbólicos.

### Quando uma pasta é recusada

O app avisa e não adiciona a pasta nestes casos:

| Mensagem | O que fazer |
|---|---|
| Essa pasta já está na biblioteca. | Nada: ela já foi adicionada. |
| Essa pasta fica dentro de uma pasta que já está na biblioteca, ou contém uma. | As duas pastas não podem ficar na biblioteca ao mesmo tempo, porque uma está dentro da outra. |
| Nenhum vídeo foi encontrado nessa pasta. | Confira se escolheu a pasta certa e se os vídeos estão em um dos formatos aceitos. |
| Essa é a pasta de dados do VibePlayer. | Escolha a pasta onde ficam seus cursos. |

## Adicionar vídeos avulsos

Para vídeos soltos, sem uma pasta de curso:

1. Clique em **Adicionar vídeos** e escolha um ou mais arquivos.
2. Escolha o destino:
   - **Criar um curso novo:** dê um nome ao curso (o app sugere o nome da pasta dos vídeos);
   - **Adicionar a "Vídeos avulsos":** os vídeos entram nesse grupo fixo, que fica no fim da biblioteca.
3. Clique em **Adicionar**.

## Quando você muda os arquivos

O app confere as pastas ao abrir e quando você clica em **Atualizar biblioteca**. Ele não acompanha mudanças em tempo real, então, depois de mexer nos arquivos com o app aberto, clique nesse botão.

Vídeos e módulos novos aparecem sozinhos na lista.

### O que significa "Indisponível"

Se o arquivo de uma aula sumiu, ela continua na lista com a marca **Indisponível** e não pode ser aberta. O app não apaga a aula de propósito: assim, quando o arquivo voltar para o mesmo lugar, a aula fica disponível de novo com o progresso intacto.

Se a pasta inteira não estiver acessível (um HD externo desconectado, por exemplo), o curso mostra **Pasta não encontrada** com o caminho esperado. Em um curso de vídeos avulsos, a mensagem é **Vídeos não encontrados**. O resto da biblioteca continua funcionando. Se for o caso do HD, basta reconectá-lo e clicar em **Atualizar biblioteca**.

## Localizar pasta

Se você moveu ou renomeou a pasta adicionada:

1. No curso com "Pasta não encontrada", clique em **Localizar pasta…**. A opção também está no menu **⋯** do curso.
2. Aponte onde a pasta está agora.

O app reconecta as aulas e mantém o progresso. Se a pasta tiver vários cursos, todos eles são reconectados de uma vez.

Se nenhuma aula conhecida for encontrada no lugar escolhido, o app avisa e pergunta se quer **Usar mesmo assim**. Nesse caso, as aulas atuais continuam indisponíveis.

"Localizar pasta" só vale para pastas. Um vídeo avulso que mudou de lugar continua indisponível: remova-o da biblioteca e adicione de novo.

## Remover da biblioteca

Clique no **⋯** do curso (ou com o botão direito sobre ele), escolha **Remover da biblioteca** e confirme.

**Nenhum arquivo é apagado do seu computador**: o curso só sai do app. Mas o progresso desse curso é apagado junto e não volta se você adicionar o curso de novo. As transcrições ficam guardadas: se o curso voltar, é só pedir de novo, sem esperar o processamento.

Alguns detalhes:

- **Aula sozinha:** só é possível remover uma aula dos cursos montados com vídeos avulsos. Nos cursos que vieram de pasta, as aulas saem junto com o curso.
- **Curso de uma pasta com "Vários cursos":** ele não volta quando você atualiza a biblioteca. Hoje, para trazê-lo de volta, é preciso remover todos os outros cursos da mesma pasta e adicionar a pasta de novo, o que apaga o progresso deles também.
