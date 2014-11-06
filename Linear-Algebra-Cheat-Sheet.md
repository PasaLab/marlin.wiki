## Core Concepts
Compared to other numerical computing environments, Marlin matrices default to column major ordering, like Breeze, but indexing is 0-based, like Numpy. 

## Creation
`sc` represents created `SparkContxt`, `rows` represents the number of rows of the matrix, `columns` represents the number of columns of the matrix, `path` represents the path in hdfs.

<table>
	<tr>
	<td><b>Operation</b></td>
        <td><b>API</b></td>
	</tr>
    <tr>
        <td>Zeroed matrix</td>
        <td>MTUtils.zerosDenVecMatrix(sc, rows, columns)</td>
	</tr>
	<tr>
        <td>Random elements (from 0 to 1) matrix</td>
        <td>MTUtils.randomDenVecMatrix(sc, rows, columns)</td>
	</tr>
    <tr>
        <td>Matrix creation from two-dimension array</td>
		<td>MTUtils.arrayToMatrix(sc, array, partitions)
        </td>
	</tr>
	<tr>
        <td>Matrix creation from text file</td>
		<td>MTUtils.loadMatrixFile(sc, path)
        </td>
	</tr>
	<tr>
        <td>Matrix creation from text files in a directory</td>
		<td>MTUtils.loadMatrixFiles(sc, path)
        </td>
	</tr>
</table>

API `randomDenVecMatrix` default gengerates elements from 0 to 1 in uniform distribution, if you want to gengerate elemnts value with different range, you can use code below

	import import edu.nju.pasalab.marlin.utils._ 
	val generator = new UniformGenerator(-1.0, 1.0)
	val rows, cols = 10000
	val mat =  MTUtils.randomDenVecMatrix(sc, rows, cols, generator)

Except uniform distribution, we also support `PoissonGenerator(mean: Double)` and  `StandardNormalGenerator(mean: Double, variance: Double)`. 