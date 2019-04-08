normalnya jika anda ingin membuat database dengan statement seperti ini: <br>
```
CREATE TABLE `test`.`mytable`
(
	`id` INT NULL ,
	`Nama` VARCHAR(120) NOT NULL ,
	`Umur` INT(50) NOT NULL ,
	PRIMARY KEY (`id`)
)
```
dalam kasus ini kita mengunakan database test<br>
untuk 'id' 'nama' 'umur' itu adalah nama colum untuk table kita dan yang di sebelah kirinya adalah type datanya ada beberapa type data dalam 
1. mysql _numeric types
2. date and time types
3. string (character and byte) types

sebenar nya masih ada data type setelah itu tapi kita akan berfokus 3 data type<br>
di numeric type ada INT dan di date and time DATE, TIME, DATETIME, TIMESTAMP, YEAR dan string type CHAR, VARCHAR, BINARY, VARBINARY, BLOB, TEXT, ENUM