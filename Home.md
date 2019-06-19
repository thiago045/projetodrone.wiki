 
Instruções para desenvolvimento de drone quadrotor.

Thiago Lima Soares


1-	Código Fonte:
O primeiro passo é realizar a leitura do sensor através do pacote kalman do arduino, ele é capaz de realizar a leitura MPU6050 e filtrar os ruidos da vibração do motor como mostrado no trecho de código abaixo.


O código fonte é capaz de realizar a leitura do MPU 6050 e filtragem dos dados através do filtro de kalman integrado ao filtro complementar. Dessa forma é possível filtrar boa parte dos ruídos de vibração causados pelos motores. Além disso o algoritmo tem dois controladores PID que agem nos 4 motores para controlar a angulação em X e Y.

O PID foi realizado através de PWM, com o sinal do PWM inserido na porta de mosfets do tipo SMD. Como foi utilizado ESP32 para o projeto, o PWM foi feito através do comando “ledcWrite”. O código também utiliza a conectividade WIFI da ESP 32 com a conexão feita de forma direta com smartphone android utilizando o aplicativo TCP cliente. Através do aplicativo é possível enviar strings para a ESP32 que são tratados e transformados em comandos. Os comandos estão na tabela abaixo.

<table border="1">
<tr>
<td>Função</td> <td>Sintaxe</td> <td>Comentário</td>
</tr>

<tr>		
<td>Set point x</td>	<td>spxnum</td>	<td>"num" será o set point em graus de x</td>
</tr>

<tr>		
<td>Set point y</td>	<td>spynum</td>	<td>"num" será o set point em graus de y</td>
</tr>

<tr>		
<td>Ligar PID e partida</td>	<td>on</td>	<td>liga o PID e parte os motores de forma gradativa.</td>
</tr>
		
<tr>		
<td>Desliga PID e motores</td>	<td>off</td>	<td>Desliga o PID e os motores</td>
</tr>	

<tr>		
<td>Constante proporcional de x </td>	<td>kpxnum</td>	<td>"num" será o valor da constante</td>
</tr>	

<tr>		
<td>Constante integral de x  </td>		<td>kixnum</td><td>"num" será o valor da constante</td>
</tr>	

<tr>		
<td>Constante derivativa de x   </td><td>kdxnum</td><td>"num" será o valor da constante</td>
</tr>		

<tr>		
<td>Constante proporcional de y </td>	<td>kpynum</td>	<td>"num" será o valor da constante</td>
</tr>	

<tr>		
<td>Constante integral de y  </td>		<td>kiynum</td><td>"num" será o valor da constante</td>
</tr>	

<tr>		
<td>Constante derivativa de y   </td><td>spynum</td><td>"num" será o valor da constante</td>
</tr>	
				

</table>

2-	Projeto mecânico e placa de controle.
O projeto 3D foi feito no software solid edge e pode ser implementado em uma impressora 3D. A placa de controle foi feita no software altium, impressa e formatada utilizando uma fresa.

3-	Os motores
Os motores utilizados foram adquiridos no mercado livre e comprados em um kit para drone Syma X5.
 

link para baixar os arquivos 3d e da placa

https://drive.google.com/drive/folders/1SbIifeUDNtIDwXhCFXAo1O3NE0bMHk1v