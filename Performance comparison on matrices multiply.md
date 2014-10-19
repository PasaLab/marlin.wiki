This post records the content we conclude in our experiments
##Experiments Environment
	Spark 1.0.1 standalone cluster：
        1 Master. CPU: Intel(R) 6-Core Xeon(R) X5660 2.80GHz, Memory: 32GB
        16 Workers. CPU: Intel(R) Quad Core E5620 Xeon(R) 2.4Ghz , Memory: 24GB 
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
        <tr>
            <td>35000 by 35000</td>
            <td>20.54GB</td>
        </tr>
</table>

##Experimental Results
As we know, Spark use [breeze](https://github.com/scalanlp/breeze/) as its linear algebra library, while breeze use [netlib-jave](https://github.com/fommil/netlib-java) to load native linear algebra library to compute operations. The performance between Java and native linear algebra library (e.g BLAS) is significant. Here we compare three conditions: Spark using our [marlinhttps://github.com/PasaLab/marlin/) to multiply the two matrices, breeze locally on a worker multiply the two matrices, Java locally on a worker multiply the two matrices. The former two conodition successfully load native BLAS, while the later one just use JVM.
You can find steps [here](https://github.com/PasaLab/marlin/wiki/How-to-load-native-linear-algebra-library) how to load native linear algebra library.

Below is the result:

<table>
	<tr>
		<td><b></b></td>
        <td><b>each matrix size:10000 by 10000</b></td>
		<td><b>each matrix size:15000 by 15000</b></td>
		<td><b>each matrix size:20000 by 20000</b></td>
		<td><b>each matrix size:25000 by 25000</b></td>
		<td><b>each matrix size:30000 by 30000</b></td>
                <td><b>each matrix size:35000 by 35000</b></td>
	</tr>
	<tr>
		<td>Marlin(with BLAS)</td>
                <td>33s</td>
		<td>72s</td>
		<td>145s</td>
		<td>320s</td>
		<td>610s</td>
                <td>980s</td>
	</tr>
	<tr>
		<td>Single-Node Breeze(with BLAS)</td>
        <td>240s</td>
		<td>920s</td>
		<td>2220s</td>
		<td>4365s</td>
		<td>NA(out of memory)</td>
                <td>NA</td>
	</tr>
	<tr>
		<td>Single-Node Java </td>
        <td>1560s</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
                <td>NA</td>
	</tr>
</table>

The performance above from using Marlin can be further improved as we haven't tuned Spark well, we will update them as more experiments are done.

When you load IndexMatrix from files, we strongly suggest you set `spark.default.parallelism` according to your environment to make sure every executor has 3 or 4 more tasks, especially when doing no so large matrices multiplication.

The argument `<block num>` hava a influence on the performance, if this value is big, which means the original matrix split into more submatrices, more small submatrices would do the multiplication operation in every executor, and the value of  `Shuffle Read`,  `Shuffle Write` during the Application stages is big. After some more experiments recently, we suggest you to set this argument small. But if the dimensions of submatrix every worker get are too large, thus resulting in a heavy load, the worker may lose connect to BlockManagerMaster which casues some tasks fail.

When using Marlin, if Spark cannot load native linear algebra library successfully, local Java will be used to compute instead. The execution time in multiplying two matrices of 10000 by 10000 will vary depending on the number of split blocks. If we set the number to `10`, the execution time will be 400s. This result is much faster than the local Java.   