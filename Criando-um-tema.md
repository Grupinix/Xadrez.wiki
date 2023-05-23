# Como criar um Tema

## O que é preciso?
Para criar um tema é simples, tenha em mente que será necessário conhecer um pouco de .css e seguir alguns padrões para as imagens.

## Primeiro passo!
Acesse o [serviço de temas](https://github.com/Grupinix/Xadrez/blob/dev/frontend/src/services/themeService.ts) e insira na lista de temas o objeto do seu tema, esse objeto precisa conter um value que será o identificador do seu tema e um label que será o nome do seu tema.

Exemplo:
```ts
{
  value: "mytheme",
  label: "Meu Tema",
},
```

## Começando a criar meu tema!
* Após ter adicionado seu tema na lista de temas, vá até a pasta [public](https://github.com/Grupinix/Xadrez/tree/dev/frontend/public) do frontend e crie uma cópia da pasta [default](https://github.com/Grupinix/Xadrez/tree/dev/frontend/public/themes/default) e altere o nome da mesma para o nome do identificador do seu tema anteriormente definido, faça o mesmo para o arquivo [default.css](https://github.com/Grupinix/Xadrez/blob/dev/frontend/public/themes/default.css).
* Após isso na pasta que você copiou irá possuir as imagens do sistema, lembre que ao edita-la é necessário que o nome e a extensão do arquivo permaneça a mesma.
* E no .css que você copiou você irá editar o estilo do tema.