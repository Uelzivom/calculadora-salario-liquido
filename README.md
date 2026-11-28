# Calculadora de Salário Líquido 2026

Contracheque 2026: quanto sobra do seu salário?

**Demo:** https://calculadora-salario-liquido-uelzivon-1729s-projects.vercel.app/

Preencha o salário bruto e veja o desconto do INSS, do Imposto de Renda e o valor líquido que cai na conta — como um contracheque. Inclui ainda o comparativo CLT × PJ.

## O que calcula (CLT)

- **INSS** por faixas progressivas (7,5% a 14%), até o teto de R$ 8.475,55.
- **IRRF:** a base é o bruto menos o INSS, menos a maior dedução entre dependentes (R$ 189,59 cada) e o desconto simplificado (R$ 607,20) — a Receita usa a mais vantajosa.
- **Lei 15.270/2025:** até R$ 5.000 de bruto o imposto cai a praticamente zero; entre R$ 5.000,01 e R$ 7.350,00 a redução diminui aos poucos; acima de R$ 7.350,00 não há redução extra.
- **Descontos em folha:** previdência privada (PGBL), vale-transporte (limitado a 6% do bruto) e outros descontos.
- **Benefícios não tributáveis:** vale-alimentação/refeição e outros benefícios, só para o total recebido.
- **Provisões:** 13º proporcional, 1/3 de férias e PLR — não caem na conta todo mês, mas fazem parte da remuneração real.
- **FGTS:** 8% do bruto, depositado pelo empregador à parte (não descontado do salário).

## Comparativo CLT × PJ

- **PJ:** valor do contrato menos impostos (Simples Nacional/ISS), INSS de contribuinte individual (11% sobre o salário mínimo, R$ 1.621,00 em 2026), contador, plano de saúde, provisão para meses sem trabalho e outros custos.
- O resultado mostra o líquido PJ efetivo mensal e o comparativo com o CLT (incluindo as provisões).

## Privacidade

Calculadora client-side, em um único arquivo. Não há login, backend nem envio de dados — tudo é calculado no navegador.

## Uso

Não há build nem dependências: basta abrir o `index.html` no navegador ou servir a pasta com qualquer servidor estático.

```bash
# exemplo
python3 -m http.server
```

## Aviso

Tabelas e regras referentes a 2026. Confira os valores antes de usar para decisões — a legislação pode mudar.

## Licença

MIT — veja `LICENSE`.
