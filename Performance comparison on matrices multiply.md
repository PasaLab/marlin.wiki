This post records the content we conclude in our experiments
##Experiments Environment
	Spark 1.0.1 standalone cluster：
        1 Master. CPU: Intel(R) 6-Core Xeon(R) X5660 2.80GHz, Memory: 32GB
        17 Workers. CPU: Intel(R) Quad Core E5620 Xeon(R) 2.4Ghz , Memory: 18GB 
	Hadoop 2.3.0      

##Experiments Data
Elements in each row of matrix is a random float number from 0 to 5, both martrices are dense. The table below is the info about the experiments data
<table>
	<tr>
		<td><b>Each martrix rows by columns</b></td>
        <td><b>Two matrix file whole size</b></td>
	</tr>
	<tr>
		<td>10000 by 10000 </td>
        <td>1.72GB</td>
	</tr>
	<tr>
		<td>15000 by 15000 </td>
        <td>3.78GB</td>
	</tr>
	<tr>
		<td>20000 by 20000 </td>
        <td>6.7GB</td>
	</tr>
	<tr>
		<td>25000 by 25000 </td>
        <td>10.48GB</td>
	</tr>
	<tr>
		<td>30000 by 30000 </td>
        <td>15.08GB</td>
	</tr>
</table>

##Experiments Result
As we know, Spark use [breeze](https://github.com/scalanlp/breeze/) as its linear algebra library, while breeze use [netlib-jave](https://github.com/fommil/netlib-java) to load native linear algebra library to compute operations. The performance between Java and native linear algebra library (e.g BLAS) is significant. Here we compare three conditions: Spark using our [Saury](https://github.com/PasaLab/saury/) to multiply the two matrices, breeze locally on a worker multiply the two matrices, Java locally on a worker multiply the two matrices. The former two conodition successfully load native BLAS, while the later one just use JVM.
You can find steps [here](https://github.com/PasaLab/saury/wiki/How-to-load-native-linear-algebra-library) how to load native linear algebra library.

Below is the result:

<table>
	<tr>
		<td><b></b></td>
        <td><b>each matrix size:10000 by 10000</b></td>
		<td><b>each matrix size:15000 by 15000</b></td>
		<td><b>each matrix size:20000 by 20000</b></td>
		<td><b>each matrix size:25000 by 25000</b></td>
		<td><b>each matrix size:30000 by 30000</b></td>
	</tr>
	<tr>
		<td>Saury
                (with BLAS)</td>
                <td>150s</td>
		<td>300s</td>
		<td>540s</td>
		<td>709s</td>
		<td>1260s</td>
	</tr>
	<tr>
		<td>Single-Node 
                   Breeze(with BLAS)</td>
        <td>240s</td>
		<td>920s</td>
		<td>2220s</td>
		<td>4365s</td>
		<td>NA(out of memory)</td>
	</tr>
	<tr>
		<td>Single-Node 
                Java Implementation</td>
        <td>1560s</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
</table>

The performance above of using Saury can still be promoted as we haven't tuning Spark yet, and more experiments will be done.

If Spark using Saury cannot load native linear algebra library successfully, which means use java to compute instead, the spending time in multiply two 10000 by 10000 matrices is flexible according to the split block num, if we set it as `10`, the time is 400s, which is still much less than local Java condition.    