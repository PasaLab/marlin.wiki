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
        <td>Ones matrix</td>
        <td>MTUtils.onesDenVecMatrix(sc, rows, columns)</td>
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
        <td>DenseVecMatrix creation from text file</td>
		<td>MTUtils.loadMatrixFile(sc, path)</td>
	</tr>
	<tr>
        <td>DenseVecMatrix creation from text files in a directory</td>
		<td>MTUtils.loadMatrixFiles(sc, path)</td>
	</tr>
	<tr>
        <td>Blockmatrix creation from text file</td>
		<td>MTUtils.loadBlockMatrixFile(sc, path)</td>
	</tr>
	<tr>
        <td>DenseVecMatrix creation from sequence file</td>
		<td>MTUtils.loadMatrixSeqFile(sc, path)</td>
	</tr>
</table>

API `randomDenVecMatrix` default gengerates elements from 0 to 1 in uniform distribution, if you want to gengerate elemnts value with different range, you can use code below

```scala
import import edu.nju.pasalab.marlin.utils._ 
val generator = new UniformGenerator(-1.0, 1.0)
val rows, cols = 10000
val mat =  MTUtils.randomDenVecMatrix(sc, rows, cols, generator)
```

Except uniform distribution, we also support `PoissonGenerator(mean: Double)` and  `StandardNormalGenerator(mean: Double, variance: Double)`. 

When load matrix from files, the orginal format can be as like `2:1, 0.0, 4 9.1`, then call method `MTUtils.loadMatrixFile`, it will generate a pair `(2L, DenseVector(1.0,0.0,4.0,9.1))` in RDD. 

## Slicing Matrices
Currently, these APIs are only suporrted in `DenseVecMatrix` type, parameters `startRow`, `endRow`, `startCol` and `endCol` are all included boundaries.
<table>
	<tr>
	<td><b>Operation</b></td>
        <td><b>API</b></td>
	</tr>
    <tr>
        <td>Extract rows of matrix</td>
        <td>sliceByRow(startRow, endRow)</td>
	</tr>
	<tr>
        <td>Extract columns of matrix</td>
        <td>sliceByColumn(startCol, endCol)</td>
	</tr>
    <tr>
        <td>get sub-Matrix</td>
		<td>getSubMatrix(startRow, endRow, startCol, endCol)
        </td>
	</tr>
</table>

## Operations
<table>
	<tr>
	<td><b>Operation</b></td>
        <td><b>API</b></td>
	</tr>
    <tr>
        <td>Matrix-matrix addition</td>
        <td>add(other: DistributedMatrix)</td>
	</tr>
	<tr>
        <td>Matrix-matrix subtraction</td>
        <td>subtract(other: DistributedMatrix)/td>
	</tr>
	<tr>
        <td>Matrix-matrix multiplication</td>
        <td>multiply(other: DistributedMatrix,
            cores: Int)</td>
	</tr>
    <tr>
        <td>Element-wise addition</td>
		<td>add(b: Double)</td>
	</tr>
	<tr>
        <td>Element-wise subtraction</td>
		<td>subtract(b: Double) <b>/</b> substactBy(b: Double)</td>
	</tr>
	<tr>
        <td>Element-wise multiplication</td>
		<td>multiply(b: Double)</td>
	</tr>
	<tr>
        <td>Element-wise division</td>
		<td>divide(b: Double) <b>/</b> divideBy(b: Double)</td>
	</tr>
	<tr>
        <td>transpose of matrix</td>
		<td>transpose()</td>
	</tr>
        <tr>
        <td>lu decompose of matrix</td>
		<td>luDecompose()</td>
	</tr>
        <tr>
        <td>cholesky decompose of matrix</td>
		<td>choleskyDecompose()</td>
	</tr>
        <tr>
        <td>inverse of matrix</td>
		<td>inverse()</td>
	</tr>
</table>

## Storage of matrix
<table>
	<tr>
	<td><b>Operation</b></td>
        <td><b>API</b></td>
	</tr>
    <tr>
        <td>Save the matrix to hdfs in text format</td>
        <td>saveToFileSystem(path)</td>
	</tr>
 	<tr>
        <td>Save the matrix to hdfs in SequenceFile format</td>
        <td>saveSequenceFile(path)</td>
	</tr>
</table>

If the original matrix is in `DenseVecMatrix` type, then call `saveToFileSystem(path)` method will save the matrix in the DenseVecMatrix text format. The output directory will store these files in which each line may be unordered. You can then call  `MTUtils.loadMatrixFiles(sc, path)` method to create matrix from these files.

On the other hand, if the original matrix is in `BlockMatrix` type, call `saveToFileSystem(path, "blockmatrix")` method will save the matrix in the  BlockMatrix text format. Otherwise, you can call `saveToFileSystem(path)`, it will do another transformation from `BlockMatrix` to `DenseVecMatrix` and store the result in DenseVecMatrix text format. 

## Others
<table>
	<tr>
        <td>print the matrix out to screen, easy usage for developers</td>
        <td>print()</td>
	</tr>
</table>