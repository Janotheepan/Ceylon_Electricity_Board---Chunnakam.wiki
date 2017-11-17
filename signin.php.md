<html>
<head>
	<title>Online Electricity billing</title>
<?php	
									if(isset($_GET["mes"]))
									{
										echo $_GET["mes"];
									}
								?>
<script src="js/jquery-2.2.3.min.js"></script>
<script src="js/jquery.validate.min.js"></script>
<script src="validation.js"></script>

	<style type="text/css">
		body{
			background-size: cover;
		}
		.aa{
			width: 340px;
			height: 300px;
			background-color: rgba(0,0,0,0.4);
			margin: 0 auto;
			margin-top: 50px;
			padding-left: 70px;
			padding-top: 10px;
			border-radius: 15px;
			-webkit-border-radius: 15px;
			-o-border-radius: 15px;
			-moz-border-radius: 15px;
			box-shadow: inset -4px -4px rgba(0,0,0,0.5);
			color: red;
			font-size: 18px;
		}
		.aa h2{
			color: white;
			font-weight: bolder;
			font-size: 28px;
		}
		.aa input[type="text"]{
			width: 300px;
			height: 35px;
			border: 0;
			border-radius: 5px;
			-webkit-border-radius: 5px;
			-o-border-radius: 5px;
			-moz-border-radius: 5px;
			padding-left: 3px;
		}
		.aa input[type="password"]{
			width: 300px;
			height: 35px;
			border: 0;
			border-radius: 5px;
			-webkit-border-radius: 5px;
			-o-border-radius: 5px;
			-moz-border-radius: 5px;
			padding-left: 3px;
		}
		.aa input[type="submit"]{
			width: 120px;
			height: 35px;
			border: 0;
			border-radius: 5px;
			-webkit-border-radius: 5px;
			-o-border-radius: 5px;
			-moz-border-radius: 5px;
			background-color: skyblue;
			font-weight: bolder;
		}
	</style>
</head>
<body>
 	<?php
		session_start();
		if (isset($_SESSION['uid'])) {
			$url = "user.php";
			header('Location:user.php ');
			exit();
		}else if (isset($_POST['signin'])) {
			$host="localhost";
			$uname="root";
			$pwd="";
			$dbname="ceb";
			$con = mysqli_connect($host,$uname,$pwd,$dbname);	

			$uid = $_REQUEST['uid'];
			$pass = md5($_REQUEST['pwd']);

			$sql = "SELECT * FROM users where uid='$uid' AND pwd='$pass'";
			$result = mysqli_query($con,$sql);

			if (mysqli_num_rows($result) == 1) {
		 	$_SESSION['uid'] = $uid;
			header('Location: user.php');
			}
			else{
				header ("location:signin.php?mes=<script>alert('The UserName OR Password is incorrect');</script>");
			}
			exit();
		}
		if (isset($_GET['signout'])) {
			session_unregister('uid');
		}
	?> 
<div class="aa">
	<h2>Sign IN</h2>
	<form id="signin" method="POST">
		<input type="text" name="uid" placeholder="UserID" required><br><br>
		<input type="password" name="pwd" placeholder="Password" required><br><br>
		<a style="padding-left: 75px;"><input type="submit" name="signin" value="SignIN"></a>
	</form>
</div>
</body>
</html>