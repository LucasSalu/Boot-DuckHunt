# DUCK HUNT JS v3.0

[Play the game](https://duckhuntjs.com)

This is an implementation of DuckHunt in Javascript and HTML5. It uses the PixiJS rendering engine, Green Sock Animations, Howler, and Bluebird Promises.

## Rendering
This game supports WebGL and Canvas rendering via the PixiJS rendering engine.

## Audio
This game will attempt to use the WebAudioAPI and fallback to HTML5 Audio if necessary. Audio is loaded and controlled via HowlerJS.

## Tweening
The animations in this game are a combination of PixiJS MovieClips built from sprite images and tweens. Since PixiJS doesn't provide a tweening API, Green Sock was used.

## Game Logic
The flow of this game is managed using Javascript. The main chunks of business logic are implemented as ES6 classes which are transpiled to ES5 using Babel.

## Working With This Repo

 - You must have [nodejs](https://nodejs.org/) installed.
 - Clone the repo into a directory of your choice
 - `cd` into that directory and run `npm install`
 - Use `npm start` to start a local webserver which will make the site available at http://localhost:8080/. Cross origin errors prevent this project from being accessed in the browser with the `file://` protocol. This will also trigger automatic builds and reloads of the page when changes are detected in the `src` directory.
 - If you want to manually cut a build of the application code run `npm run build`
 
## Working With Audio and Visual Assets
This repo ships with committed dist files to make it easy for developers to get up and running. If you really want to get into some leet haxing and change the way
this game looks and sounds then you'll need to work with audio and image sprites. The following tasks make that possible: 

 - To rebuild audio assets use `npm run audio` (there is a hard dependency on [ffmpeg](https://ffmpeg.org/download.html) to run this task)
 - To rebuild image assets use `npm run images` (there is a hard dependency on [texturepacker](https://www.codeandweb.com/texturepacker/download) to run this task)

## Bugs
Please report bugs as [issues](https://github.com/MattSurabian/DuckHunt-JS/issues).

## Contributing
Pull requests are welcome! Please ensure code style and quality compliance with `npm run lint` and include any built files.




# DUCK HUNT JS v3.0

[Jogar](https://duckhuntjs.com)

Esta é uma implementação do DuckHunt em Javascript e HTML5. Utiliza o motor de renderização PixiJS, Green Sock Animations, Howler e Bluebird Promises.

## Renderização
Este jogo suporta renderização via WebGL e Canvas por meio do motor de renderização PixiJS.

## Áudio
O jogo tentará utilizar a WebAudioAPI e, caso necessário, fará fallback para o HTML5 Audio. O áudio é carregado e controlado via HowlerJS.

## Tweening
As animações deste jogo são uma combinação de MovieClips do PixiJS construídos a partir de imagens de sprite e tweens. Como o PixiJS não oferece uma API de tweening, foi utilizado o Green Sock.

## Lógica do Jogo
O fluxo do jogo é gerenciado com Javascript. Os principais blocos de lógica de negócio são implementados como classes ES6, que são transpiladas para ES5 usando Babel.

## Trabalhando com este Repositório

- É necessário ter o [nodejs](https://nodejs.org/) instalado.
- Clone o repositório em um diretório de sua escolha.
- Acesse esse diretório com `cd` e execute `npm install`.
- Use `npm start` para iniciar um servidor web local, que disponibilizará o site em http://localhost:8080/. Erros de cross origin impedem que este projeto seja acessado no navegador pelo protocolo `file://`. Isso também acionará builds automáticos e recarregamentos da página quando alterações forem detectadas no diretório `src`.
- Para gerar manualmente um build do código da aplicação, execute `npm run build`.

## Trabalhando com Assets de Áudio e Visuais
Este repositório já inclui arquivos `dist` para facilitar a inicialização dos desenvolvedores. Se você quiser se aprofundar e modificar a aparência ou os sons do jogo, será necessário trabalhar com sprites de áudio e imagem. As seguintes tarefas tornam isso possível:

- Para reconstruir os assets de áudio, use `npm run audio` (há dependência obrigatória do [ffmpeg](https://ffmpeg.org/download.html) para executar esta tarefa).
- Para reconstruir os assets de imagem, use `npm run images` (há dependência obrigatória do [texturepacker](https://www.codeandweb.com/texturepacker/download) para executar esta tarefa).

## Bugs
Por favor, reporte bugs como [issues](https://github.com/MattSurabian/DuckHunt-JS/issues).

## Contribuindo
Pull requests são bem-vindos! Certifique-se de verificar o estilo e a qualidade do código com `npm run lint` e inclua os arquivos de build gerados.

