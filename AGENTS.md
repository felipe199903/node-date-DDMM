# node-date-DDMM

API que recebe uma data como DDMM e devolve AAAA-MM-DD, no ano atual.

**Stack:** Node.js, Express e Moment.

## Estrutura

- `src/app.js`: servidor e rota.

## Comandos

```bash
npm install
npm start  # http://localhost:3000/2211
```

## Cuidados

- O ano vem do relógio do servidor. Não há testes automáticos.
