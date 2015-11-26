```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	<style>
		[required]{
			border-color: green;
			box-shadow:0px 0px 5px green;
		}
		:invalid{
			border-color:red;
			box-shadow: 0px 0px 5px red;
		}
		
	</style>
</head>
<body>
	<table>
		<tr>
			<td>Nombre</td>
			<td><input type="text" required></td>
		</tr>
		<tr>
			<td>Apellidos</td>
			<td><input type="text"required></td>
		</tr>
		<tr>
			<td>Email</td>
			<td><input type="email"placeholder="ej:info@email.com"></td>
		</tr>
		<tr>
			<td><input type="date" value="2012-07-02"></td>
		</tr>
		<tr>
			<td>Encuesta</td>
			<td><input type="range" max="10" min="1"value="5"></td>
		</tr>
		<tr>
			<td>Color</td>
			<td><input type="color"></td>
		</tr>
	
	</table>
</body>
</html>
```
![](http://grabilla.com/05b1a-8697f033-44a8-4ce8-9128-9ff6c122d9e2.png)