這個語法可以找出在SQL Server中建立的procedure, 並按建立時間由最新的開始排

select * from sys.procedures
order by create_date desc

如果我想要找出function, 並且一樣要以建立時間由最新的開始排 , 要如何下語法





