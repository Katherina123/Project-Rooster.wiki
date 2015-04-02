<?php

include ("config.php");

#############################
#							#
#							#
#		  login.php  		#
#							#
#							#
#############################

// If users want to logout, this function will do the trick; reachable at login.php?action=logout
function userLogout($action) {
	if ($action == 'logout') {
		session_start();
		$_SESSION = array();
		session_destroy();
		header("Location: index.php?action=uitgelogd");
		exit;
	}
}

// Connect to MySQL database with PDO
function mysqlConnect() {
	$connection = new PDO('mysql:dbname='.DB_NAME.';host='.DB_HOST,DB_USER,DB_PASSWORD);
	$connection->setAttribute(PDO::ATTR_EMULATE_PREPARES, false);
	$connection->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
	return $connection;
}

// This function checks if user exists in database, and if true, check if submitted password matches stored hash. If that's true, it makes a session. If not, decline request and send user back to index.php with an error message.
function sqlLoginCheck($username,$password) {
	session_start();
	
	$password;
	$username;
	
	$connection = mysqlConnect();
	
	$stmt = $connection->prepare('SELECT * FROM intranet_users WHERE username = :username');
	$stmt->bindParam(':username', $username);
	$stmt->execute();
	
	$row = $stmt->fetch(PDO::FETCH_ASSOC);
	
	// $stored_hash = $row['password'];
	$fetchpassword = $row['password'];
	$fetchusername = $row['username'];
		
	//$hasher = new PasswordHash(8, false);
	//$check = $hasher->CheckPassword($password,$stored_hash);
	
	/*if ($check) {
		$_SESSION['ingelogd'] = 1;
		$_SESSION['username'] = $fetchusername;
		header("Location: dashboard.php");
		exit;
	} */ 
	
	if($password == $fetchpassword && $username == $fetchusername){
				$_SESSION['ingelogd'] = 1;
		$_SESSION['username'] = $fetchusername;
		header("Location: dashboard.php");
		exit;
	}
	else {
		header("Location: index.php?action=foutief");
		exit;
	}
}

// To enable login-only pages, use checkLogin();
function checkLogin() {
	session_start();
	if ($_SESSION['ingelogd'] != 1) {
		header("Location: index.php?action=inloggen");
		exit;
	}
}

// Might be useful for later use, e.g. adding new users to database and hashing is required. Also used for hash debugging.
function generateHash() {
	$password = 'wachtwoord';
	$hasher = new PasswordHash($hash_cost_log2, $hash_portable);
	$hash = $hasher->HashPassword($password);
	echo $hash;
}

#############################
#							#
#							#
#		template.php		#
#							#
#							#
#############################

function generateHeader() {
	$userrole = getUserrole();
	
	echo '<li><a href="dashboard.php"><img src="images/dashboard.png" alt="" />Dashboard</a></li>';
	/*
	if($userrole == 3) {
		echo '<li><a href="?app=mysql"><img src="images/mysql.png" alt="" />Beheer Roosters</a></li>';
	} */
	if($userrole == 3 || $userrole == 2) {
	echo '<li><a href="?app=mysql"><img src="images/mysql.png" alt="" />Beheer Roosters</a></li>';
	echo '<li><a href="?app=users"><img src="images/users.png" alt="" />Personeel</a></li>';
	}
	echo '<li><a href="login.php?action=logout"><img src="images/logout.png" alt="" />Uitloggen</a></li>';
}

function generateHeaderLogin() {
	$name = getSessionName();
	$userrole = getUserrole();
	
	if($userrole == 0) {
		$userrole = 'geblokkeerd';
	}
	elseif($userrole == 1) {
		$userrole = 'deelnemer';
	}
	elseif($userrole == 2) {
		$userrole = 'beheerder';
	}
	elseif($userrole == 3) {
		$userrole = 'administrator';
	}
	else {
		exit("Fout met het verwerken van uw gebruikersrol.");
	}
	
	echo '<p>Welkom, ', $name, '! U bent ingelogd als ', $userrole , '.</p>';
}

function generateError() {
	if(isset($_GET['error']) == '403') {
		echo '<div class="error"><p>Je hebt geen toestemming om deze pagina te bekijken. Neem contact op met een administrator.</p></div>';
	}
}

// Generate footer content for template. Wrapped within <footer> and </footer> @ template.
function generateFooter() {
	echo '<p>&copy; ';
	echo date("Y");
	echo ' ';
	echo COPYRIGHT;
	echo ' - ';
	echo SYSTEM_NAME;
	echo ' v';
	echo VERSION;
	echo '</p>';
}

#############################
#							#
#							#
#		dashboard.php		#
#							#
#							#
#############################

function getApp() {
	
	// Checken welke 'app' er geladen dient te worden in het dashboard
	if(isset($_GET['app'])) {
/*		if ($_GET['app'] == 'mysql') { // dashboard.php?app=mysql
			return getMySQL(); // geef functie getMySQL weer
		}
*/

		if ($_GET['app'] == 'mysql' && !isset($_GET['action'])) { // dashboard.php?app=users
			return getMySQL();
		}
	
		if($_GET['app'] == 'mysql' && $_GET['action'] == 'new') {
		return getWork();
	}
		
		if ($_GET['app'] == 'users' && !isset($_GET['action'])) { // dashboard.php?app=users
			return getUsers();
		}
		
		if ($_GET['app'] == 'users' && $_GET['action'] == 'new') { // dashboard.php?app=users&action=new
			if($_GET['app'] == 'users' && $_GET['action'] == 'new' && isset($_GET['submit']) == 'true') {
				return getInsertNewUser();
			}
			else {
				return getCreateNewUser();
			}
		}
		if ($_GET['app'] == 'users' && $_GET['action'] == 'edit') { // dashboard.php?app=users&action=new
			return getEditUser();
		}
	}
	
	if($_GET['app'] == 'mededelingen' && $_GET['action'] == 'new') {
		return getCreateNewMededeling();
	}
	else {
		return getDefault(); // dashboard.php
	}
}

// Function to execute for the MySQL-app.
function getMySQL() {
	$userrole = getUserrole();
	if($userrole == 3 || $userrole == 2) {
		if($userrole == 3) {
			echo '<p><a href="?app=mysql&action=new">Maak nieuwe data aan</a> | <a href="?app=mysql&action=new">Wijzig bestaande data</a> </p>';

					
		}

		getRooster();
	}
	
	else {
		header("Location: dashboard.php?error=403");
		exit;
	}
}

//Function rooster tonen.
function getRooster() {
	$connection = mysqlConnect();

 // Find out how many items are in the table
    $total = $connection->query('SELECT COUNT(*) FROM intranet_users')->fetchColumn();

    // How many items to list per page
    $limit = 20;

    // How many pages will there be
    $pages = ceil($total / $limit);

    // What page are we currently on?
    $page = min($pages, filter_input(INPUT_GET, 'page', FILTER_VALIDATE_INT, array(
        'options' => array(
            'default'   => 1,
            'min_range' => 1,
        ),
    )));

    // Calculate the offset for the query
    $offset = ($page - 1)  * $limit;

    // Some information to display to the user
    $start = $offset + 1;
    $end = min(($offset + $limit), $total);

    // The "back" link
    $prevlink = ($page > 1) ? '<a href="?app=users&page=1" title="Eerste pagina">&laquo;</a> <a href="?app=users&page=' . ($page - 1) . '" title="Vorige pagina">&lsaquo;</a>' : '<span class="disabled">&laquo;</span> <span class="disabled">&lsaquo;</span>';

    // The "forward" link
    $nextlink = ($page < $pages) ? '<a href="?app=users&page=' . ($page + 1) . '" title="Volgende pagina">&rsaquo;</a> <a href="?app=users&page=' . $pages . '" title="Laaste pagina">&raquo;</a>' : '<span class="disabled">&rsaquo;</span> <span class="disabled">&raquo;</span>';

    // Prepare the paged query
    $stmt = $connection->prepare('SELECT * FROM intranet_users ORDER BY id LIMIT :limit OFFSET :offset');

    // Bind the query params
    $stmt->bindParam(':limit', $limit, PDO:: PARAM_INT);
    $stmt->bindParam(':offset', $offset, PDO:: PARAM_INT);
    $stmt->execute();

    // Do we have any results?
    if ($stmt->rowCount() > 0) {
        // Define how we want to fetch the results
        $stmt->setFetchMode(PDO::FETCH_ASSOC);
        $iterator = new IteratorIterator($stmt);

        // Display the results	
echo '<table><tr>';
echo '<td><h1>X</h1></td>';
  echo '   <td>Maandag</td>		';
  echo '   <td>Dinsdag</td> ';
 echo '	<td>Woensdag</td>';
  echo '   <td>Donderdag</td>	'	;
  echo '   <td>Vrijdag</td>';
 echo '	<td>Zaterdag</td>	'	;
  echo '   <td>Zondag</td>';
 echo '	<td>Totaal</td>';
 echo '	<td>Pauze</td>';
  echo '	<td>Salaris</br>week</td>';
 echo '</tr>';
		foreach ($iterator as $row) {
 echo ' <tr><td>';
echo $row['firstname'];
 echo '<tr>';
 
		}

	}
}

// Functie Data aanmaken aan gebruiker
function getWork() {

	echo '<h1><a href="dashboard.php">Het terras</a> &rsaquo; <a href="dashboard.php?app=users">Roosters</a> &rsaquo; <a href="dashboard.php?app=users&action=new">setup</a></h1>';
	echo '<form enctype="multipart/form-data" action="?app=users&action=new&submit=true" method="post">';
	echo '<p><label for="userrole"><strong>Personeelslid:</strong></label><br />';
	echo '<select name="userrole" id="userrole">';
	echo '<option value="3" name="admin">Pierre</option>';
	echo '<option value="2" name="medewerker">Jan</option>';
	echo '<option value="1" name="gebruiker">Gebruiker</option>';
	echo '<option value="0" name="geblokkeerd">Geblokkeerd</option>';
	echo '</select></p>';
}

// Function to execute for the Users-app.
function getUsers() {
	
	$userrole = getUserrole();
	
	if($userrole == 3 || $userrole == 2) {
	/*$connection = mysqlConnect();
	
	$stmt = $connection->prepare('SELECT * FROM intranet_users');
	$stmt->execute();
	
	if(!$stmt) {
		return '<h1><a href="dashboard.php">Tagmania</a> &rsaquo; <a href="dashboard.php?app=users">Gebruikers</a></h1>
				<p>Op dit moment is het niet mogelijk om gegevens uit de database te halen. Probeer het later nog een keer.</p>';
		exit;	
	}
	
	$rows = $stmt->fetchAll(PDO::FETCH_ASSOC);
	
	echo '<h1><a href="dashboard.php">Tagmania</a> &rsaquo; <a href="dashboard.php?app=users">Gebruikers</a></h1>';
	if($row['user_role'] = 3) {
		echo '<p><a href="?app=users&action=new">Maak nieuwe gebruiker aan</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="?app=users&action=edit">Wijzig bestaande gebruiker</a></p>';
	}
	echo '<table><thead><td>ID:</td><td>Gebruikersnaam:</td><td>Naam:</td><td>E-mail:</td><td>Gebruikersrol:</td><td>Accountstatus:</td></thead>';
	
	foreach ($rows as $row) {
		echo '<tr><td>';
		echo $row['id'];
		echo '</td><td>';
		echo $row['username'];
		echo '</td><td>';
		echo $row['voornaam'];
		echo ' ';
		echo $row['achternaam'];
		echo '</td><td>';
		echo $row['email'];
		echo '</td><td>';
		if($row['user_role'] == 3) {
			echo 'Admin';
		}
		elseif($row['user_role'] == 2) {
			echo 'Medewerker';
		}
		elseif($row['user_role'] == 1) {
			echo 'Klant';
		}
		elseif($row['user_role'] == 0) {
			echo 'Geblokkeerd';
		}
		else {
			echo 'Niet beschikbaar...';
		}
		echo '</td><td>';
		if($row['active'] == true) {
			echo 'Actief';
		}
		else {
			echo 'Inactief';
		}
		echo '</td>';
		echo '</tr>';
	}
	
	echo '</table>';*/
	if($row['user_role'] = 3) {
		echo '<p><a href="?app=users&action=new">Maak nieuwe gebruiker aan</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="?app=users&action=edit">Wijzig bestaande gebruiker</a></p>';
	}
	echo getPagination();
	}
	else {
		header("Location: dashboard.php?error=403");
		exit;
	}
}

// ?app=users&action=new&submit=true
function getCreateNewUser() {
	echo '<h1><a href="dashboard.php">Het Terras</a> &rsaquo; <a href="dashboard.php?app=users">Gebruikers</a> &rsaquo; <a href="dashboard.php?app=users&action=new">Nieuwe gebruiker aanmaken</a></h1>';
	echo '<p><a href="?app=users">Bekijk gebruikersoverzicht</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="?app=users&amp;action=edit">Wijzig bestaande gebruiker</a></p>';
	echo '<form enctype="multipart/form-data" action="?app=users&action=new&submit=true" method="post">';
	echo '<p><label for="username"><strong>Gebruikersnaam:</strong></label><br />';
	echo '<input type="text" name="username" id="username" /></p>';
	echo '<p><label for="password"><strong>Wachtwoord:</strong></label><br />';
	echo '<input type="password" name="password" id="password" value="" /></p>';
	echo '<p><label for="email"><strong>E-mailadres:</strong></label><br />';
	echo '<input type="email" name="email" id="email" /></p>';
	echo '<p><label for="firstname"><strong>Voornaam:</strong></label><br />';
	echo '<input type="text" name="firstname" id="firstname" /></p>';
	echo '<p><label for="surname"><strong>Achternaam:</strong></label><br />';
	echo '<input type="text" name="surname" id="surname" /></p>';
	echo '<p><label for="userrole"><strong>Gebruikersrol:</strong></label><br />';
	echo '<select name="userrole" id="userrole">';
	echo '<option value="3" name="admin">Admin</option>';
	echo '<option value="2" name="medewerker">Medewerker</option>';
	echo '<option value="1" name="gebruiker">Gebruiker</option>';
	echo '<option value="0" name="geblokkeerd">Geblokkeerd</option>';
	echo '</select></p>';
	echo '<p><label for="language"><strong>Taal:</strong></label><br />';
	echo '<select name="language" id="language">';
	echo '<option value="0" name="dutch">Nederlands</option>';
	echo '<option value="1" name="french">Frans</option>';
	echo '<option value="2" name="german">Duits</option>';
	echo '</select></p>';
	echo '<p><label for="active"><strong>Actief/inactief:</strong></label><br />';
	echo '<select name="active" id="active">';
	echo '<option value="1" name="1" selected>Actief</option>';
	echo '<option value="0" name="0">Inactief</option>';
	echo '</select></p>';
	echo '<input type="submit" name="submit" id="submit" value="Nieuwe gebruiker aanmaken &rsaquo;" />';
	echo '</form>';
}

function getInsertNewUser() {
	
	if(isset($_POST['submit'])) {
					
		$username = $_POST['username'];
		$password = $_POST['password'];
		$email = $_POST['email'];
		$firstname = $_POST['firstname'];
		$surname = $_POST['surname'];
		$userrole = $_POST['userrole'];
		$language = $_POST['language'];
		$active = $_POST['active'];
			
		function generateInsertNewUser($password,$username,$email,$firstname,$surname,$userrole,$language,$active) {
			$hasher = new PasswordHash(8, FALSE);
			$hash = $hasher->HashPassword($password);

			if (strlen($hash) < 20)
				fail('Failed to hash new password');
			unset($hasher);
					
			echo $username;
			echo '<br />';
			echo $hash;
			echo '<br />';
			echo $email;
			echo '<br />';
			echo $firstname;
			echo ' ';
			echo $surname;
			echo '<br />';
			
			switch($userrole) {
				case 0:
					echo 'Geblokkeerd';
					break;
				case 1:
					echo 'Deelnemer';
					break;
				case 2:
					echo 'Beheerder';
					break;
				case 3:
					echo 'Admin';
					break;
			}
			echo '<br />';
			switch($language) {
				case 0:
					echo 'Nederlands';
					break;
				case 1:
					echo 'Frans';
					break;
				case 2:
					echo 'Duits';
					break;
			}
			echo '<br />';
			switch($active) {
				case 0:
					echo 'Inactief';
					break;
				case 1:
					echo 'Actief';
					break;
			}
		}
		
		function isValidUsername($username) {
		
			$lowercase = preg_match('@[a-z]@', $username);
			$number    = preg_match('@[0-9]@', $username);
	
			if($lowercase || $number || strlen($username) >= 2) {
				return true;
			}
			else {
				return false;
			}
		}
		
		function isValidPassword($password) {
			
			// min 8 characters, a-z, A-Z, 0-9 and special characters are allowed
			
			if(preg_match('~^\S*(?=\S{8,})(?=\S*[a-z])(?=\S*[A-Z])(?=\S*[\W])(?=\S*[\d])\S*$~', $password)) {
				return true;
			}
			else {
				return false;
			}
		}
		
		function isValidEmail($email) {
			if(filter_var($email, FILTER_VALIDATE_EMAIL)) {
				return true;
			}
			else {
				return false;
			}
		}
		
		// Here you can redefine error messages
		
		define('errorFirstname','Uw voornaam dient uit tenminste twee tekens te bestaan.');
		define('errorSurname','Uw achternaam dient uit tenminste twee tekens te bestaan.');
		define('errorUsername','Uw gebruikersnaam dient uit tenminste twee tekens te bestaan, waarvan minimaal één letter en/of één cijfer.');
		define('errorPassword','Uw wachtwoord dient uit tenminste acht tekens te bestaan, waarvan één hoofdletter, één kleine letter, één cijfer en één <abbr title="! @ # $ % ^ & * ( ) - _ + = \' ; : / . ,">speciaal</abbr> teken.');
		define('errorEmail','Uw e-mailadres dient de volgende structuur te hebben: voorbeeld@domeinnaam.nl.');
		
		
		$error = false;
		$error1 = '';
		$error2 = '';
		$error3 = '';
		$error4 = '';
		$error5 = '';
		
		function createError($error1,$error2,$error3,$error4,$error5) {
			if($error1) {
				echo $error1;
				echo '<br />';
			}
			if($error2) {
				echo $error2;
				echo '<br />';
			}
			if($error3) {
				echo $error3;
				echo '<br />';
			}
			if($error4) {
				echo $error4;
				echo '<br />';
			}
			if($error5) {
				echo $error5;
				echo '<br />';
			}
		}
		
		if(strlen($firstname)<2) {
			$error = true;
			$error1 = errorFirstname;
		}
		
		if(strlen($surname)<2) {
			$error = true;
			$error2 = errorSurname;
		}
		
		if(!isValidUsername($username)) {
			$error = true;
			$error3 = errorUsername;
		}
		
		if(!isValidPassword($password)) {
			$error = true;
			$error4 = errorPassword;
		}
		
		if(!isValidEmail($email)) {
			$error = true;
			$error5 = errorEmail;
		}
		
		if($error) {
			createError($error1,$error2,$error3,$error4,$error5);
		}
		else {
			generateInsertNewUser($password,$username,$email,$firstname,$surname,$userrole,$language,$active);
		}
		
		/*$connection = mysqlConnect();
		
		$stmt = $connection->prepare('SELECT * FROM intranet_users WHERE username = :username');
		$stmt->bindParam(':username', $username);
		$stmt->execute();
		
		$row = $stmt->fetch(PDO::FETCH_ASSOC);*/
	}
	else {
		header("Location: dashboard.php?app=users&action=new");
	}
}

function getEditUser() {
	echo '<h1><a href="dashboard.php">Het Terras</a> &rsaquo; <a href="dashboard.php?app=users">Gebruikers</a> &rsaquo; <a href="dashboard.php?app=users&action=new">Bestaande gebruiker wijzigen</a></h1>';
	echo '<p><a href="?app=users">Bekijk gebruikersoverzicht</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="?app=users&amp;action=new">Maak nieuwe gebruiker aan</a></p>';
	echo '<p>Het is op dit moment niet mogelijk om een bestaande gebruiker te wijzigen.</p>';
}

// Function to execute for the default (landing) page of dashboard.php
function getDefault() {
	$userrole = getUserrole();
	
	if($userrole == 0) {
		return '<h1><a href="dashboard.php">Het Terras</a> &rsaquo; <a href="dashboard.php">Verbannen</a></h1>
				<p>Je bent (tijdelijk) verbannen van de Het Terras website. Als je denkt dat je ten onrechte bent verbannen: neem <a href="pepijn@vanleeuwen.tf">contact op met de administrator</a>.</p>';
	}
	elseif($userrole == 1 || $userrole == 2) {
		echo '<h1><a href="dashboard.php">Het Terras</a> &rsaquo; <a href="dashboard.php">Dashboard</a></h1>
			<p>Welkom, '.getSessionName().'!</p>';
		echo getMededelingen(); // haal alle mededelingen op
	}
	elseif($userrole == 3) {
		echo '<h1><a href="dashboard.php">Het Terras</a> &rsaquo; <a href="dashboard.php">Dashboard</a></h1>
				<p>Welkom, '.getSessionName().'!</p>
				<p>Je bent ingelogd als administrator.</p>
				<p><a href="dashboard.php?app=mededelingen&action=new">Voeg nieuwe mededeling toe &rsaquo;</a></p>';
		echo getMededelingen(); // haal alle mededelingen op
	}
	
}

// Function to execute to manage user roles from MySQL. 0 = banned user, 1 = normal user, 2 = employee (moderator) and 3 = admin (can create/demod other admins)
function getUserrole() {
	$connection = mysqlConnect();
	
	$username = htmlentities($_SESSION['username']);
	$stmt = $connection->prepare('SELECT * FROM intranet_users WHERE username = :username');
	$stmt->bindParam(':username', $username);
	$stmt->execute();
	
	$row = $stmt->fetch(PDO::FETCH_ASSOC);
	
	$userrole = $row['user_role'];
	
	if($userrole == 3) {
		return $userrole = 3;
	}
	
	if($userrole == 2) {
		return $userrole = 2;
	}
	
	if($userrole == 1) {
		return $userrole = 1;
	}
	
	if($userrole == 0) {
		return $userrole = 0;
	}
}

function getSessionName() {
	$connection = mysqlConnect();
	
	$username = htmlentities($_SESSION['username']);
	$stmt = $connection->prepare('SELECT * FROM intranet_users WHERE username = :username');
	$stmt->bindParam(':username', $username);
	$stmt->execute();
	
	$row = $stmt->fetch(PDO::FETCH_ASSOC);
	
	$firstname = $row['firstname'];
	$surname = $row['surname'];
	
	$name = $firstname.' '.$surname;
	
	return $name;
}

function getPagination() {

	$connection = mysqlConnect();
	
    // Find out how many items are in the table
    $total = $connection->query('SELECT COUNT(*) FROM intranet_users')->fetchColumn();

    // How many items to list per page
    $limit = 20;

    // How many pages will there be
    $pages = ceil($total / $limit);

    // What page are we currently on?
    $page = min($pages, filter_input(INPUT_GET, 'page', FILTER_VALIDATE_INT, array(
        'options' => array(
            'default'   => 1,
            'min_range' => 1,
        ),
    )));

    // Calculate the offset for the query
    $offset = ($page - 1)  * $limit;

    // Some information to display to the user
    $start = $offset + 1;
    $end = min(($offset + $limit), $total);

    // The "back" link
    $prevlink = ($page > 1) ? '<a href="?app=users&page=1" title="Eerste pagina">&laquo;</a> <a href="?app=users&page=' . ($page - 1) . '" title="Vorige pagina">&lsaquo;</a>' : '<span class="disabled">&laquo;</span> <span class="disabled">&lsaquo;</span>';

    // The "forward" link
    $nextlink = ($page < $pages) ? '<a href="?app=users&page=' . ($page + 1) . '" title="Volgende pagina">&rsaquo;</a> <a href="?app=users&page=' . $pages . '" title="Laaste pagina">&raquo;</a>' : '<span class="disabled">&rsaquo;</span> <span class="disabled">&raquo;</span>';

    /*echo '<div id="paging"><p>', $prevlink, ' Page ', $page, ' of ', $pages, ' pages, displaying ', $start, '-', $end, ' of ', $total, ' results ', $nextlink, ' </p></div>';*/
	
	// Display the paging information
	
	echo '<div id="paging"><p>', $prevlink, ' Pagina ', $page, ' van ', $pages, ' ' , $nextlink ,'</p><p>Er worden ', $start, '-', $end, ' resultaten weergegeven van totaal ', $total, ' resultaten.</p></div>';

    // Prepare the paged query
    $stmt = $connection->prepare('SELECT * FROM intranet_users ORDER BY id LIMIT :limit OFFSET :offset');

    // Bind the query params
    $stmt->bindParam(':limit', $limit, PDO:: PARAM_INT);
    $stmt->bindParam(':offset', $offset, PDO:: PARAM_INT);
    $stmt->execute();

    // Do we have any results?
    if ($stmt->rowCount() > 0) {
        // Define how we want to fetch the results
        $stmt->setFetchMode(PDO::FETCH_ASSOC);
        $iterator = new IteratorIterator($stmt);

        // Display the results
		echo '<table><thead><td>ID:</td><td>Gebruikersnaam:</td><td>Naam:</td><td>E-mail:</td><td>Gebruikersrol:</td><td>Accountstatus:</td></thead>';
        foreach ($iterator as $row) {
            echo '<tr><td>';
			echo $row['id'];
			echo '</td><td>';
			echo $row['username'];
			echo '</td><td>';
			echo $row['firstname'];
			echo ' ';
			echo $row['surname'];
			echo '</td><td>';
			echo $row['email'];
			echo '</td><td>';
			if($row['user_role'] == 3) {
				echo 'Admin';
			}
			elseif($row['user_role'] == 2) {
				echo 'Beheerder';
			}
			elseif($row['user_role'] == 1) {
				echo 'Deelnemer';
			}
			elseif($row['user_role'] == 0) {
				echo 'Geblokkeerd';
			}
			else {
				echo 'Niet beschikbaar';
			}
			echo '</td><td>';
			if($row['active'] == true) {
				echo 'Actief';
			}
			else {
				echo 'Inactief';
			}
			echo '</td>';
			echo '</tr>';
        }
		echo '</table>';

    } 
	else {
        echo '<p>Er konden geen resultaten worden weergegeven. Probeer het later nog een keer.</p>';
    }
	
	// Display the paging information
    echo '<div id="paging"><p>', $prevlink, ' Pagina ', $page, ' van ', $pages, ' ' , $nextlink, ' </p></div>';
}

function getMededelingen() {
	
	$connection = mysqlConnect();
	
	$limit = 50;
	
	// Prepare the paged query
    $stmt = $connection->prepare('SELECT * FROM terras_mededelingen ORDER BY id DESC LIMIT :limit');

    // Bind the query params
    $stmt->bindParam(':limit', $limit, PDO:: PARAM_INT);
    $stmt->execute();

    // Do we have any results?
    if ($stmt->rowCount() > 0) {
		
		// Define how we want to fetch the results
        $stmt->setFetchMode(PDO::FETCH_ASSOC);
        $iterator = new IteratorIterator($stmt);

		foreach ($iterator as $row) {
			echo '<h2>'.$row['title'].'</h2>';
			echo '<p>Geplaatst door: '.$row['author'].'&nbsp;&nbsp;|&nbsp;&nbsp;'.$row['date'].'</p>';
			echo $row['text'];
		}
	}
	else {
		echo 'Er zijn op dit moment geen mededelingen.';
	}
}

function getRedirect403() {
	header("Location: dashboard.php?error=403");
}

function getCreateNewMededeling() {
	$userrole = getUserrole();
	
	if($userrole == 3 || $userrole == 2) {
		if($_SERVER['REQUEST_METHOD'] == 'POST' && !empty($_POST['title']) && !empty($_POST['author']) && !empty($_POST['mededeling'])) {
			$connection = mysqlConnect();
			
			$stmt = $connection->prepare("INSERT INTO terras_mededelingen (title,text,author,date) VALUES (:title, :mededeling, :author, CURRENT_TIMESTAMP)");
			
			$stmt->execute(array(':title' => $_POST['title'], ':author' => $_POST['author'], ':mededeling' => $_POST['mededeling'],));
			
			header("Location: dashboard.php?app=mededeling&action=done");
			exit;
		}
		else {	
			echo '<form action="dashboard.php?app=mededelingen&action=new" method="post">';
			echo '<h1><a href="dashboard.php">Het Terras</a> &rsaquo; Nieuwe mededeling toevoegen</h1>';
			echo '<label for="title"><strong>Titel:</strong></label><br />';
			echo '<input type="text" id="title" name="title" size="50" /><br />';
			echo '<label for="author" id="author" name="author" /><strong>Auteur:</strong><br />';
			echo '<input type="text" name="author" id="author" size="50" /><br />';
			echo '<label for="mededeling"><strong>Mededeling:</strong></label><br />';
			echo '<textarea name="mededeling" id="mededeling" cols="100" rows="15"></textarea><br />';
			echo '<input type="submit" id="submit" name="submit" value="Maak nieuwe mededeling aan &rsaquo;" />';
			echo '</form>';
		}
	}
	else {
		getRedirect403();
		exit;
	}
}