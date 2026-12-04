# Salary tax in 20 countries, 2026: how much of your salary you keep

Open dataset: the share of a gross salary that an employee keeps after income tax and social security in **20 countries under 2026 rules**, at €30,000, €60,000 and €120,000 a year (single, no children). Also the employer cost, the tax wedge (OECD definition), the marginal rate, and figures adjusted for purchasing power.

**Interactive comparator (any salary):** [Salary tax comparator 2026](https://borbur.net/tools/salary-tax-comparator/) · [Comparador de impuestos sobre el sueldo](https://borbur.net/es/herramientas/comparador-impuestos-sueldo/)
**Full report with charts and method:** [Salary tax 2026: 20 countries compared](https://borbur.net/topics/salary-tax-2026-20-countries/) · [Impuestos sobre el sueldo 2026 en 20 países](https://borbur.net/es/temas/impuestos-sueldo-2026-20-paises/)

By [Borja Burguillos](https://borbur.net/about/) (ORCID [0009-0007-3531-7605](https://orcid.org/0009-0007-3531-7605)), author of [Why Bitcoin Had to Exist](https://borbur.net/books/why-bitcoin-had-to-exist/) and [Stablecoins for a Better World](https://borbur.net/books/stablecoins-for-a-better-world/).

## Headline table

Share of gross salary kept by the employee, 2026, sorted by the €60,000 column.

| Country | Keeps at €30k | Keeps at €60k | Keeps at €120k | Net on €60k | Tax wedge at €60k |
|---|---|---|---|---|---|
| UAE (expatriates) | 100.0% | 100.0% | 100.0% | €60,000 | 0.0% |
| UAE (nationals) | 89.0% | 89.0% | 89.0% | €53,400 | 22.6% |
| Russia | 86.8% | 85.7% | 83.8% | €51,392 | 30.5% |
| United States | 87.0% | 83.7% | 76.9% | €50,194 | 22.3% |
| Switzerland | 87.8% | 82.2% | 76.2% | €49,308 | 24.6% |
| United Kingdom | 86.0% | 79.0% | 68.4% | €47,403 | 30.4% |
| Singapore | 79.3% | 77.1% | 81.4% | €46,278 | 34.2% |
| Sweden | 81.5% | 75.9% | 61.8% | €45,529 | 42.3% |
| Ireland | 87.6% | 74.9% | 61.7% | €44,925 | 32.7% |
| Canada | 81.3% | 74.5% | 66.5% | €44,679 | 30.1% |
| Mexico | 78.8% | 73.7% | 70.2% | €44,194 | 39.7% |
| Netherlands | 92.5% | 73.5% | 59.6% | €44,094 | 37.7% |
| China | 78.1% | 72.5% | 71.3% | €43,518 | 45.3% |
| Japan | 78.4% | 72.4% | 64.6% | €43,431 | 35.9% |
| Spain | 77.1% | 69.1% | 62.3% | €41,436 | 47.7% |
| France | 76.5% | 68.6% | 62.8% | €41,149 | 52.0% |
| Portugal | 73.0% | 63.4% | 55.2% | €38,025 | 48.8% |
| Italy | 78.1% | 62.6% | 55.8% | €37,555 | 51.8% |
| Germany | 70.7% | 62.6% | 57.1% | €37,551 | 48.4% |
| Belgium | 77.3% | 62.0% | 51.4% | €37,220 | 50.4% |
| Poland | 71.1% | 61.6% | 59.4% | €36,953 | 48.9% |

The UAE has no personal income tax: expatriates keep 100%; UAE nationals pay an 11% pension contribution.

## Files

- [salary-tax-2026.csv](salary-tax-2026.csv) and [salary-tax-2026.json](salary-tax-2026.json): 60 rows (20 countries x 3 salaries).

| Column | Meaning |
|---|---|
| country, country_name, reference | ISO code, name, and the region or city the rules refer to |
| gross_eur | gross annual salary in euros |
| kept_share | net pay / gross pay |
| income_tax_share, employee_contributions_share | income tax and employee social contributions as a share of gross |
| employer_contributions_share | employer social contributions as a share of gross |
| tax_wedge | (income tax + employee and employer contributions) / total labour cost |
| marginal_rate | tax and contributions on the next euro earned |
| net_eur, employer_cost_eur | net pay and total employer cost in euros |
| kept_share_expat | kept share for a foreign employee where the rules differ (UAE) |
| ppp_intl_usd, kept_share_ppp, tax_wedge_ppp | same salary at purchasing-power parity |

Method, sources per country and caveats: see the [report](https://borbur.net/topics/salary-tax-2026-20-countries/). Exchange rates and rules as of November 2026.

## Cite

Burguillos, B. (2026). *Salary tax in 20 countries, 2026*. borbur.net. https://borbur.net/topics/salary-tax-2026-20-countries/

## Licence

CC BY 4.0: free to use, including commercially, with credit "Borja Burguillos, borbur.net" and a link.

## Go deeper on borbur.net

- [Take-home pay index 2026](https://borbur.net/topics/take-home-pay-index-2026/) · [Índice de sueldo neto 2026](https://borbur.net/es/temas/indice-sueldo-neto-2026/)
- [Take-home pay by country calculator](https://borbur.net/tools/take-home-pay-by-country/) · [Sueldo neto por país](https://borbur.net/es/herramientas/sueldo-neto-por-pais/)
- [Employer cost calculator, 17 countries](https://borbur.net/tools/employer-cost-calculator/) · [Coste de un empleado para la empresa](https://borbur.net/es/herramientas/coste-empleado-empresa/)
- Employer cost head-to-heads: [Spain vs UAE](https://borbur.net/topics/spain-vs-uae-employer-cost/) · [UAE vs UK](https://borbur.net/topics/uae-vs-uk-employer-cost/) · [UAE vs Singapore](https://borbur.net/topics/uae-vs-singapore-employer-cost/) · [Spain vs Portugal](https://borbur.net/topics/spain-vs-portugal-employer-cost/) · [Germany vs Netherlands](https://borbur.net/topics/germany-vs-netherlands-employer-cost/) · [US vs Canada](https://borbur.net/topics/us-vs-canada-employer-cost/)
- [Spain vs Dubai salary](https://borbur.net/topics/spain-vs-dubai-salary/) · [Spain net salary calculator](https://borbur.net/tools/spain-net-salary-calculator/) · [Beckham Law calculator](https://borbur.net/tools/beckham-law-calculator/)
- [Relocation cost calculator](https://borbur.net/tools/relocation-cost-calculator/) · [Tax residency day counter](https://borbur.net/tools/tax-residency-day-counter/)
- [UAE pay guide](https://borbur.net/topics/uae-pay/) · [UAE gratuity calculator](https://borbur.net/tools/uae-gratuity-calculator/)
- API and MCP server for AI assistants: [borbur.net/developers](https://borbur.net/developers/)

## More open data and tools

- [spain-pension-calculator](https://github.com/Borbur14/spain-pension-calculator): Spain retirement pension 2026
- [spain-salary-calculator-2026](https://github.com/Borbur14/spain-salary-calculator-2026): Spain net salary, Beckham Law, Spain vs Dubai/US/UK
- [digital-money-for-hr](https://github.com/Borbur14/digital-money-for-hr): stablecoin and pay glossary
- All datasets: [borbur.net/data/](https://borbur.net/data/)
