# APTASK1
Sure! I’ll break this down step by step so you can set up a local development environment for PHP and MySQL and also configure Git and GitHub for version control.


---

1. Install PHP, MySQL, and a Web Server

You can either install PHP, MySQL, and Apache individually, or use an all-in-one solution like XAMPP or MAMP.

Option A: Using XAMPP (Windows, macOS, Linux)

1. Download XAMPP: https://www.apachefriends.org/index.html


2. Install XAMPP following the instructions.


3. Start Apache and MySQL from the XAMPP control panel.


4. Test PHP:

Go to the XAMPP htdocs folder (usually C:\xampp\htdocs or /Applications/XAMPP/htdocs).

Create a file index.php with:

<?php
phpinfo();
?>

Open browser and visit http://localhost/index.php.
You should see PHP configuration info.





---

Option B: Manual Installation (Linux example)

# Update packages
sudo apt update

# Install Apache
sudo apt install apache2

# Install PHP
sudo apt install php libapache2-mod-php php-mysql

# Install MySQL
sudo apt install mysql-server

# Start Apache and MySQL
sudo systemctl start apache2
sudo systemctl start mysql

Test PHP: Create index.php in /var/www/html/ with <?php phpinfo(); ?> and access http://localhost/index.php.


---

2. Set Up a Database

1. Open phpMyAdmin via XAMPP: http://localhost/phpmyadmin


2. Or use MySQL CLI:

mysql -u root -p
CREATE DATABASE my_database;
EXIT;




---

3. Install Git

Windows

1. Download Git: https://git-scm.com/download/win


2. Install with default settings.


3. Open Git Bash and check version:

git --version



Linux/macOS

sudo apt install git       # Ubuntu/Debian
git --version


---

4. Configure Git

git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"


---

5. Create a Local Git Repository

1. Navigate to your project folder:

cd C:/xampp/htdocs/myproject


2. Initialize Git:

git init


3. Add files and commit:

git add .
git commit -m "Initial commit"




---

6. Connect to GitHub

1. Create a repository on GitHub: https://github.com/new


2. Link your local repo:

git remote add origin https://github.com/username/repository.git
git branch -M main
git push -u origin main




---

7. Workflow Tips

Always git pull before making changes.

Commit frequently with meaningful messages:

git add .
git commit -m "Added login page"
git push

Use .gitignore to exclude files like vendor/, node_modules/, or sensitive config files.



---

✅ Result:
You now have a local PHP + MySQL environment and a GitHub version-controlled project ready for development.


---

If you want, I can also make a step-by-step diagram showing the entire environment setup and workflow so it’s easier to follow visually.

Do you want me to do that?
