# Limitações do Bubble Level & Inclinometer

Mantido pelo desenvolvedor (lapnito.cz s.r.o.). Verificado nas lojas em 2026-11-27.

## Qual é a precisão do Bubble Level & Inclinometer?

As páginas das lojas não informam um valor de precisão para o Bubble Level & Inclinometer. O README do repositório afirma que celulares modernos (de 2020 em diante) podem chegar a cerca de 0.1 a 0.3 graus após uma calibração correta, comparável a muitos níveis de bolha físicos de uso doméstico. Considere isso uma estimativa do desenvolvedor, não uma tolerância certificada.

## Ele é preciso o bastante para construção profissional?

Não quando as tolerâncias são muito apertadas. O README diz que, para construção profissional que exige precisão de cerca de 0.02 graus, um nível a laser dedicado ainda é o recomendado.

## Quando uma leitura não é confiável?

- Antes da calibração. As duas páginas apresentam o assistente de calibração de 180 graus como a base para confiar em uma leitura.
- Depois de colocar ou tirar a capinha sem trocar de perfil. A página do Google Play diz que os perfis salvos existem para que uma capinha não tire a precisão.
- Quando a barra de confiança está baixa. A barra é calculada a partir da oscilação do sensor.
- Quando o próprio celular é diferente. O README liga a precisão ao acelerômetro e ao giroscópio do aparelho.

## Qual é a menor tolerância que posso definir?

A menor faixa de tolerância do Bubble Level & Inclinometer é 0.1 grau. As faixas listadas no Google Play são 0.1, 0.2, 0.5 e 1.0 graus. O README menciona uma faixa de até 5 graus; a página da loja não, por isso estas páginas seguem a loja.

## Quanto histórico o app guarda?

O Bubble Level & Inclinometer guarda 500 registros de medição. Exporte o histórico como CSV se precisar de um registro mais longo.

## A medição de inclinação pela câmera serve como levantamento topográfico?

Não. A página do Google Play descreve o modo Camera como uma forma de medir "the slope you can see" (a inclinação que você vê) em um telhado, uma rampa ou uma encosta. As fontes não dão nenhum valor de precisão para isso.

## Uma inclinação predefinida significa que minha rampa ou escada está dentro da norma?

Não. As predefinições, como rampa ADA 1:12 e escada 35 graus, dão um alvo e uma leitura de quanto você está fora ("how far off"). As fontes não afirmam que o app certifica a conformidade com qualquer norma.

## O que as fontes não informam?

- As versões mínimas do iOS e do Android não são informadas na página da loja.
- O tamanho do download não é informado na página da loja.
- O número de idiomas da interface não é informado na página da loja.

## Quando outra ferramenta é a melhor escolha?

Um nível de bolha físico ou um nível a laser dedicado é a melhor escolha quando o trabalho exige uma tolerância mais apertada do que o sensor de um celular oferece, como observa o README.

Veja [recursos](features.md) e [privacidade](privacy.md).
