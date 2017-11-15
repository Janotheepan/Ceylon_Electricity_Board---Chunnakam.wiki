<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Online Electricity Billing</title>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<link href="css/style.css" rel="stylesheet" type="text/css" />
<link rel="stylesheet" type="text/css" href="css/coin-slider.css" />
<script type="text/javascript" src="js/cufon-yui.js"></script>
<script type="text/javascript" src="js/cufon-titillium-250.js"></script>
<script type="text/javascript" src="js/jquery-1.4.2.min.js"></script>
<script type="text/javascript" src="js/script.js"></script>
<script type="text/javascript" src="js/coin-slider.min.js"></script>

<style type="text/css">
  .aa{
      width: 470px;
      height: 470px;
      background-color: rgba(0,0,0,0.4);
      margin: 0 auto;
      margin-top: 50px;
      padding-left: 50px;
      padding-top: 10px;
      border-radius: 15px;
      -webkit-border-radius: 15px;
      -o-border-radius: 15px;
      -moz-border-radius: 15px;
      color: red;
      box-shadow: inset -4px -4px rgba(0,0,0,0.5);
      font-size: 18px;
    }
    .aa input[type="text"]{
      width: 400px;
      height: 35px;
      border: 0;
      border-radius: 5px;
      -webkit-border-radius: 5px;
      -o-border-radius: 5px;
      -moz-border-radius: 5px;
      padding-left: 15px;
    }
    .aa input[type="password"]{
      width: 400px;
      height: 35px;
      border: 0;
      border-radius: 5px;
      -webkit-border-radius: 5px;
      -o-border-radius: 5px;
      -moz-border-radius: 5px;
      padding-left: 15px;
    }
    .aa textarea{
      width: 400px;
      height: 150px;
      border: 0;
      border-radius: 5px;
      -webkit-border-radius: 5px;
      -o-border-radius: 5px;
      -moz-border-radius: 5px;
      padding-left: 15px;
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
    .aa button{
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
<div class="main">
  <div class="header">
    <div class="header_resize">
      <div class="logo">
        <h1><a href="index.html"><span>C</span>eylon<span>E</span>lectricity<span>B</span>oard <small>Chunnakam</small></a></h1>
      </div>
      <div class="menu_nav">
        <ul>
          <li><a href="index.html"><span>Home Page</span></a></li>
          <li><a href="services.html"><span>Services</span></a></li>
          <li class="active"><a href="complaints.php"><span>Complaints</span></a></li>
          <li><a href="signin.php"><span>Sign In</span></a></li>
        </ul>
      </div>
      <div class="clr"></div>
    </div>
  </div>

  <?php
    session_start();
     if (!empty($_POST['submit2'])) {
      $host="localhost";
      $uname="root";
      $pwd="";
      $dbname="ceb";
      $con = mysqli_connect($host,$uname,$pwd,$dbname); 

      $uid = $_POST['uid'];
      $pass = md5($_POST['pwd']);

      $sql="SELECT * FROM users where uid='$uid' AND pwd='$pass'";
      $result = mysqli_query($con, $sql);

      if (mysqli_num_rows($result)==1) {
      $_SESSION['uid'] = $uid;
      // if(!empty($_POST['submit2'])){
      $s = "INSERT INTO complaints(uid,complaint) values('$_POST[uid]','$_POST[comments]')";
      mysqli_query($con,$s);
    // }
      }
      else{
        echo '<script>alert("The UserName OR Password is INCORRECT");</script>';
      }

     }

  ?>

  <div class="aa">
        <br>
  <form id="complaint" method="post">
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#0d6887" size="6.5px">File a Complaint</font><br><br>
        <input type="text" name="uid" size="60px" placeholder="UserID"><br><br>
        <input type="Password" name="pwd" size="60px" placeholder="Password"><br><br>
        <textarea name="comments" cols="60" rows="10" font-size="5px"></textarea><br><br>
        <right><button type="reset" name="reset">Clear</button></right>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       <left><input type="submit" name="submit2" size="60px" value="Save Complaint"></left><br><br>
  </form>
  </div>

<script src="js/jquery-2.2.3.min.js"></script>
<script src="js/jquery.validate.min.js"></script>
<script src="validation.js"></script>
  <br><br><br>




  <?php
      $host="localhost";
      $uname="root";
      $pwd="";
      $dbname="ceb";
      $con = mysqli_connect($host,$uname,$pwd,$dbname); 

  $sql2 = "SELECT uid,complaint FROM complaints group by cid desc";
  $res = mysqli_query($con,$sql2);

  echo "<center>";
  echo "<table border = '0' bgcolor = 'white' width = '50%'>";
  echo "<tr bgcolor='#b2b2b2'>";
  echo "<th height='40px'><font color='#0d6887' size='5px'>User Id</font></th><th height='40px'><font color='#0d6887' size='5px'>Complaint</font></th>";
  echo "</tr>";

  while($row = mysqli_fetch_array($res)){
    echo "<tr>";
    echo "<td height='40px'>".$row['uid']."</td><td height='40px'>".$row['complaint']."</td>";
    echo "</tr>";
  }

  echo "</table>";
  echo "</center>";
  ?>

<br><br>


  <center>
  <div class="fbg">
    <div class="fbg_resize">
      <div class="col c1">
        <h2><span>Image</span> Gallery</h2>
        <img src="images/gal1.jpg" width="90" height="90" alt="" class="gal" /><img src="images/gal2.jpg" width="90" height="90" alt="" class="gal" /><img src="images/gal3.jpg" width="90" height="90" alt="" class="gal" /><img src="images/gal4.jpg" width="90" height="90" alt="" class="gal" /><img src="images/gal5.jpg" width="90" height="90" alt="" class="gal" /><img src="images/gal6.jpg" width="90" height="90" alt="" class="gal" /><img src="images/gal7.jpg" width="90" height="90" alt="" class="gal" /><img src="images/gal8.jpg" width="90" height="90" alt="" class="gal" /> </div>
      <div class="col c2">
        <h2><span>Services</span> Overview</h2>
        <p>We are prviding online access to the users, they can add or edit their personal details. The usage is enered by the appropriate worker as well.</p>
        <ul class="fbg_ul">
          <li><a>Usage updation.</a></li>
          <li><a>Usage calculation.</a></li>
          <li><a>Billing.</a></li>
          <li><a>Rigister new customers.</a></li>
          <li><a>Update existing customer details.</a></li>
          <li><a>Complaint on services.</a></li>
        </ul>
      </div>
      <div class="col c3">
        <h2><span>Contact</span> Us</h2>
        <p>We are providing uninterrrupted services to the whole jaffna district. Here is producing power by the disel engines and now having laxabana power also.</p>
        <p class="contact_info"> <span>Address:</span> No.24/1, Staion road, Chunnakam.<br />
          <span>Telephone:</span> +94 021 224 4030<br />
      </div>
      <div class="clr"></div>
    </div>
  </div>
  </center>
  <br>
<div align=center>&copy; Copyrighted by SLGov, Designed by <a href='https://www.facebook.com/jano.theepan.3' target="blank">M.J.Theepan</a></div>
</div>
</body>
</html>