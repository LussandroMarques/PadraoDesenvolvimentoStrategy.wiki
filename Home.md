<h1 align="center">Strategy</h1>

<h2>Padrão Strategy</h2>
<p>O Strategy é um padrão que deve ser utilizado quando uma classe possuir
diversos algoritmos que possam ser utilizados de forma intercambiável. A solução
proposta pelo padrão consiste em delegar a execução do algoritmo para uma instância que compõe a classe principal. Dessa forma, quando a funcionalidade for invocada, no momento de execução do algoritmo, será invocado um método da instância que a compõe.</p>
<h3>Como assim?</h3><p> Em Outros termos, temos uma classe que dependendo de certas circunstâncias deve realizar comportamentos diferentes, assim para reduzir o uso de condicionais na classe criamos um interface que será recebida como construtor desta classe e criamos classes implementando essa interface para cada comportamento. portanto dessa forma podemos estabelecer o comportamento da classe no momento da instância </p>

<h2>Estrutura do padrão Strategy</h2>
 <img src="https://robsoncastilho.files.wordpress.com/2011/04/strategy.gif?w=788" alt="Strategy" align="center">
