<!DOCTYPE>
<html>
	<head>
	  <title>Form page</title>
	  <style>
	  .erorr{
		  red colour
	  }
	  .sucsess{
		  green colour
	  }
	  <?php echo "please fill the form";?>
	  </style>
	</head>
	<body>
	<form action="POST.php" method="get">
<div>
            <label for="username">Username:</label><br><br>
            <input type="text" name="username" id="username" required>
        </div>
        <div>
            <label for="email">Email:</label><br><br>
            <input type="email" name="email" id="email" required>
        </div>
        <div>
            <label for="password">Password:</label><br><br>
            <input type="password" name="password" id="password" required>
        </div>
        <div>
            <label for="phone">Phone Number:</label><br><br>
            <input type="text" name="phone" id="phone" required>
        </div>
        <div>
            <label for="salary">Salary:</label><br><br>
            <input type="number" name="salary" id="salary" required>
        </div>
        <div>
		<br><br>
            <input type="submit" value="Submit">
        </div>
    </form>
</body>
</html>

<style>
	do not fill data{
		show colour red
	}
		 fill data{
		show colour green
	}
	</style>