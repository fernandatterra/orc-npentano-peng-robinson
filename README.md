# ORC com n-pentano e reaquecimento (Peng–Robinson)

Modelo computacional em Python de um ciclo Rankine orgânico (ORC) com n-pentano, expansão em
dois estágios e reaquecimento intermediário. A equação de estado cúbica de Peng–Robinson é
implementada integralmente no código (fator Z, propriedades residuais e saturação por
igualdade de fugacidades). Trabalho 4 de Termodinâmica I, Instituto de Química, UERJ.

## Pergunta investigada

O aumento da temperatura de reaquecimento melhora simultaneamente a potência líquida e a
eficiência térmica, com a carga térmica total fixa em 5,0 MW?

## Resultados principais

| Caso | Potência líquida | Eficiência térmica | Vazão |
|---|---|---|---|
| T_reaq = 187,49 °C (limite viável, ponto de máximo) | 726,9 kW | 14,54 % | 6,920 kg/s |
| T_reaq = 220 °C | 679,4 kW | 13,59 % | 6,230 kg/s |

- A faixa viável de T_reaq é de 187,49 a 220 °C. Abaixo disso o reaquecedor teria de resfriar o fluido.
- Potência líquida e eficiência diminuem juntas, e os dois máximos coincidem, porque
  η = Ẇ_liq / Q̇_total e Q̇_total é fixo.
- A saída da turbina 2 é sempre vapor superaquecido (o n-pentano é um fluido "seco").

## Como executar

```bash
git clone https://github.com/fernandatterra/orc-npentano-reaquecimento.git
cd orc-npentano-reaquecimento
pip install -r requirements.txt
python orc_npentano_reaquecimento.py
```

O programa executa os testes de consistência, a varredura de T_reaq (150 a 220 °C), a
validação e a análise de sensibilidade, e grava gráficos e tabelas em `resultados_orc/`
(cerca de 10 segundos). Para rodar sem abrir janelas de gráficos, defina `SHOW_PLOTS = False`
no início do código.

## Modelo

- **Equação de estado:** Peng–Robinson. O fator Z vem das raízes da cúbica.
- **Propriedades:** h e s = gás ideal (Cp(T) do Reid, Prausnitz & Poling) + resíduo da equação de estado.
- **Saturação:** igualdade de fugacidades por substituição sucessiva, com chute inicial de Wilson.
- **Estados dados por (P, s) ou (P, h):** método de Brent.
- **Referência de h e s:** gás ideal a 298,15 K e 1 bar (h = s = 0).
- **Hipóteses de projeto** (todas em `CycleParams`): η_bomba = 0,75; η_turbinas = 0,80;
  perda de carga de 2 % no aquecedor e no reaquecedor; condensador isobárico.

## Validação

- Testes internos de consistência (relação de Clapeyron, igualdade de fugacidades, ida e volta dos solvers etc.).
- Comparação com o CoolProp, usado apenas para validar, nunca como modelo: Psat a 35 °C com
  erro de −0,11 %; potência líquida e eficiência do ciclo com erro de −0,44 %.
- Exercício resolvido de Peng–Robinson para o metano (material da disciplina) reproduzido com
  erro inferior a 0,06 % em a e b.

## Referências

- Reid, Prausnitz & Poling. *The Properties of Gases and Liquids*, 4. ed., 1987.
- Peng & Robinson. *Ind. Eng. Chem. Fundam.*, 15(1), 1976. DOI 10.1021/i160057a011
- Bell et al. (CoolProp). *Ind. Eng. Chem. Res.*, 53, 2014. DOI 10.1021/ie4033999
- Kezrane et al. *Eur. J. Electr. Eng.*, 20(2), 2018. DOI 10.3166/EJEE.20.151-169
- Li et al. *Energy Convers. Manag.*, 199, 2019. DOI 10.1016/j.enconman.2019.111968
