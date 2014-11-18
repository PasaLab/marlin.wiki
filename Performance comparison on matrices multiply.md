This post records the content we conclude in our experiments
##Experiments Environment
	Spark 1.0.1 standalone cluster：
        1 Master. CPU: Intel(R) 6-Core Xeon(R) X5660 2.80GHz, Memory: 32GB
        16 Workers. CPU: Intel(R) Quad Core E5620 Xeon(R) 2.4Ghz , Memory: 24GB 
	Hadoop 2.3.0      

##Experiments Data
When two large-scale matrices multiply, the method used in multiplication refers to the [CARMA](http://www.cs.berkeley.edu/~odedsc/papers/bfsdfs-mm-ipdps13.pdf) algorithm, but unlike the MPI implementation in that paper, implementation on top of Spark cannot avoid shuffle phase, which will influence the performance. Elements in each row of matrix is a random float number from 0 to 5, both martrices are dense. The table below is the info about the experiments data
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
As we know, Spark use [breeze](https://github.com/scalanlp/breeze/) as its linear algebra library, while breeze use [netlib-jave](https://github.com/fommil/netlib-java) to load native linear algebra library to compute operations. The performance between Java and native linear algebra library (e.g BLAS) is significant. Here we compare three conditions: Spark using our [marlin](https://github.com/PasaLab/marlin/) to multiply the two matrices, breeze locally on a worker multiply the two matrices, Java locally on a worker multiply the two matrices. The former two conodition successfully load native BLAS, while the later one just use JVM.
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

-----------------

If the two input matrices are not both large, the method used in multiplication could be broadcast-approach. Here we compare the performance of Marlin to ScaLAPACK(use [SUMMA](https://www.netlib.org/lapack/lawns/lawn96.ps) algorithm), HAMA, single-node R in the same development environment. You can see the performance compariance on three different cases below:
<table>
	<tr>
		<td><b>Matrx dimension</b></td>
        <td><b>Marlin</b></td>
		<td><b>SUMMA</b></td>
		<td><b>HAMA</b></td>
		<td><b>R</b></td>
	</tr>
	<tr>
		<td>512000x1000x1000</td>
        <td>5s</td>
		<td>10.6s</td>
		<td>1250s</td>
		<td>148s</td>
	</tr>
	<tr>
		<td>1024000x1000x1000</td>
        <td>10s</td>
		<td>20.3s</td>
		<td>3000s</td>
		<td>297s</td>
	</tr>
	<tr>
		<td>1536000x1000x1000</td>
        <td>12s</td>
		<td>29s</td>
		<td>NA</td>
		<td>906s</td>
	</tr>
	<tr>
		<td>2048000x1000x1000</td>
        <td>13s</td>
		<td>39s</td>
		<td>NA</td>
		<td>3302s</td>
	</tr>
	<tr>
		<td>2560000x1000x1000</td>
        <td>16s</td>
		<td>79s</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
	<tr></tr>
	<tr>
		<td>65536x128x65536</td>
        <td>7s</td>
		<td>7s</td>
		<td>NA</td>
		<td>1163s</td>
	</tr>
	<tr>
		<td>81920x128x81920</td>
        <td>8s</td>
		<td>9.7s</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
	<tr>
		<td>98304x128x98304</td>
        <td>10s</td>
		<td>15s</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
	<tr>
		<td>114688x128x114688</td>
        <td>13s</td>
		<td>17s</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
	<tr>
		<td>131072x128x131072</td>
        <td>16s</td>
		<td>21.4s</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
</table>

![Alt text](./pic/fig.jpg)

When you load DenseVecMatrix from files, we strongly suggest you set `spark.default.parallelism` according to your environment to make sure every executor has 2 or 3 more tasks, especially when doing no so large matrices multiplication.

When using Marlin, if Spark cannot load native linear algebra library successfully, local Java will be used to compute instead. 