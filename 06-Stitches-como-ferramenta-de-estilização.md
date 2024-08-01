Vou estar utilizando o [Stitches](https://stitches.dev/docs/introduction) como ferramente de estilização para a construção desse Design System.

Basicamente o Stitches é uma biblioteca de super leve e de alto desempenho com foco na arquitetura de componentes e na experiência do desenvolvedor. Ou seja, leve simples e facil de utilizar.

## Configuração

- Vou instalar o `stitches` como dependencia de produção, pois nem todas as aplicações que poderão ou deverão utilizar o stitches.
```bash
  npm i @stitches/react
```

- Em seguida dentro da pasta `src`vou criar uma nova pasta `styles`
  - Dentro dela vou criar um arquivo `index.ts`, que vai ficar as configurações do `stitches`. Que basicamente é seguir a documentação, utilizando os tokens que já tinhámos definido antes. Que no final teria isso: 

    ```ts
      import { createStitches } from '@stitches/react';
      
      export const { 
          styled,
          css,
          globalCss,
          keyframes,
          getCssText,
          theme,
          createTheme,
          config,
        } = createStitches({
        theme: {
          colors: colors,
          fontSizes: fontSizes,
          fontWeights: fontWeights,
          fonts: fonts,
          lineHeights: lineHeights,
          raii: radii, //border-radius
          space: space
        }
      });


    ``` 

- Após essa configuração, já vai ser possivel utilizar o `stitches` lá no componente. Como no exemplo a seguir: 

  ```jsx
    import {styled} from './styles';

    const Button = styled('button', {
      fontFamily: '$default',
      backgroundColor: '$morais500',
      borderRadius: '$md'
    });

    export function App() {
      return <Button>Hello World</Button>
    }
  ``` 

- Outra configuração relevante do stitches, que vou fazer aqui, e utilizar a propriedade `themeMap`, para remapear a referencia de uma propriedade para um token especifico. Que neste caso vou atribuir o token de `space`(_que possuí valores um pouco mais genericos_)

  [Ver na documentação](https://stitches.dev/docs/api#thememap)

```ts
  import { createStitches, defaultThemeMap } from '@stitches/react';

  createStitches({
    themeMap: {
      ...defaultThemeMap, // Vai carregar os defaultTheme do stitches, para não perder as referências padrões
      height: 'space',   //Adicionando a refernecia para o token de espace
      width: 'space',
    },
    //... resto do codido
  })
```

## E a visualização desses componentes? 

Para conseguir visualizar os componentes vou estar configurando o Storybook, que vou detalhar no proximo tópico.