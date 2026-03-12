# cavalo

/*
 * Autoria: Isabely Caconde e Gabriely Alves
 * * Data: 12/03/2026
* Descrição: 
* O Haras Cavalos Brilhantes compra cavalos com frequência. Ler a quantidade de cavalos
* adquiridos recentemente, calcular a quantidade de ferraduras necessárias para os novos cavalos e exibir
* a quantidade de novos cavalos e sua respectiva quantidade de ferraduras.
*/
programa

{
	
	funcao inicio()
	{
		inteiro quantidade_cavalos
		inteiro quantidade_ferraduras
		escreva("quantos cavalos voce tem? ")
		leia(quantidade_cavalos)	
		quantidade_ferraduras=(quantidade_cavalos)*4
		escreva("A quantidade de cavalos adquiridos é: ", quantidade_cavalos)
		escreva("São necessarias: ",quantidade_ferraduras," ferraduras")

     }
}
