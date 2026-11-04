# VibePlayer

O VibePlayer é um programa para computador (Windows, macOS e Linux) para assistir a cursos em vídeo guardados na sua máquina. Foi feito para aquele curso que você comprou e que veio só com os arquivos de vídeo, sem nenhuma plataforma: o app organiza as aulas e lembra onde você parou.

![Tela do VibePlayer tocando uma aula, com a lista de cursos à direita](https://raw.githubusercontent.com/DanielVieiraFernandes/VibePlayer/develop/docs/screenshots/player-tocando.png)

## Em que pé está o projeto

> **Atenção:** esta wiki descreve a **v0.2.0**. Confira em [Releases](https://github.com/DanielVieiraFernandes/VibePlayer/releases) se ela já está disponível.
>
> A **v0.1.0** é só a base inicial do app: ela **não** tem biblioteca de cursos, reprodução de vídeo nem transcrição.

## O que o app faz

Estas funções chegam na v0.2.0:

- **Organiza seus cursos:** você aponta uma pasta e o app monta a lista de cursos, módulos e aulas, na ordem certa ("2 - …" antes de "10 - …").
- **Toca as aulas:** com controles de volume, velocidade (de 0,5× a 2×), tela cheia e atalhos de teclado.
- **Lembra onde você parou:** guarda a posição de cada aula e mostra quanto falta para terminar o curso.
- **Passa para a próxima aula sozinho:** com uma contagem de 5 segundos que você pode cancelar.
- **Transcreve as aulas:** transforma a fala em texto no seu computador, e clicar em um tempo leva o vídeo àquele ponto.
- **Guarda seus dados no seu computador:** com backups automáticos todos os dias.

## O que está planejado

Estas funções **ainda não existem**. As abas *Chat*, *Resumo* e *Pontos principais* aparecem no app, mas ainda não fazem nada:

- chat com uma IA que conhece o conteúdo da aula;
- resumo da aula;
- principais pontos da aula, com links que levam o vídeo direto ao momento certo.

## Sistemas testados

Até agora, o app só foi testado de verdade no **Windows**. Há pacotes para macOS e Linux, mas eles ainda não passaram por essa verificação, então podem aparecer problemas nesses sistemas.

## Páginas desta wiki

- [[Instalação]]: requisitos, como baixar e como abrir o app.
- [[Adicionando cursos|Adicionando-cursos]]: como colocar seus cursos no app.
- [[Assistindo às aulas|Assistindo-às-aulas]]: controles, atalhos e progresso.
- [[Transcrição]]: como gerar o texto das aulas, tempos esperados e legendas aceitas.
- [[Perguntas frequentes|FAQ]]: onde ficam seus dados, como zerar o app e como restaurar um backup.

## Contribuições

O código do VibePlayer é público para consulta, mas o app **não é software livre**: veja os termos na [licença](https://github.com/DanielVieiraFernandes/VibePlayer/blob/develop/LICENSE).

**Este projeto não aceita contribuições externas.** Pull requests não serão revisados nem incorporados.
