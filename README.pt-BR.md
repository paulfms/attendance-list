# Attendance List

[English](./README.md) · **Português**

## Sobre

Digite um nome para registrar uma chegada. Cada cartão mostra o nome e o horário de inclusão. A lista dura enquanto a página estiver aberta.

## Capturas em diferentes dispositivos

![Attendance List · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Attendance List · Tablet](./docs/screenshots/tablet.jpg) | ![Attendance List · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`src/pages/Home/index.jsx`](./src/pages/Home/index.jsx) | O estado do React guarda as presenças. Uma requisição separada busca o perfil do cabeçalho no GitHub. |
| [`src/Components/Card`](./src/Components/Card) | Exibe o nome e o horário de cada registro. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/Applistadepresenca/blob/ad58394451971961c1e6ccbd8dbee3f89a35ce73/README.md)

## Como testar localmente

Use Node.js 22 e npm. Abra o endereço local indicado pelo Vite.

```sh
npm ci
npm run dev
```

Adicione dois nomes diferentes e compare os horários de entrada. Recarregue para iniciar outra lista.
