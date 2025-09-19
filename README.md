# Programming-part1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registration Validation</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
        }

        h1 {
            color: blue;
        }

        label {
            color: blue;
        }

        button {
            background-color: blue;
            color: white;
            border: none;
            padding: 10px;
            cursor: pointer;
        }

        button:hover {
            background-color: #0000cc;
        }

        #message {
            font-weight: bold;
        }

        .success {
            color: blue;
        }

        .error {
            color: red;
        }
    </style>
</head>
<body>
    <h1>Registration Validation</h1>
    <form id="validationForm">
        <label for="username">Username:</label>
        <input type="text" id="username" required><br><br>
        <label for="password">Password:</label>
        <input type="password" id="password" required><br><br>
        <label for="phoneNumber">Cell Phone Number:</label>
        <input type="tel" id="phoneNumber" required><br><br>
        <button type="submit">Register</button>
        <p id="message"></p>
    </form>

    <script>
        let registeredUsers = {};

        function validateUsername(username) {
            return username.includes('_') && username.length <= 5;
        }

        function validatePassword(password) {
            return password.length >= 8 && /[A-Z]/.test(password) && /\d/.test(password) && /[^a-zA-Z0-9]/.test(password);
        }

        function validateCellPhone(phoneNumber) {
            return /^\+27\d{9}$/.test(phoneNumber);
        }

        function validateInput(username, password, phoneNumber) {
            let usernameValid = validateUsername(username);
            let passwordValid = validatePassword(password);
            let phoneNumberValid = validateCellPhone(phoneNumber);

            return {
                username: usernameValid,
                password: passwordValid,
                cell_phone: phoneNumberValid,
                login_successful: usernameValid && passwordValid && phoneNumberValid
            };
        }

        document.getElementById('validationForm').addEventListener('submit', function(event) {
            event.preventDefault();
            const username = document.getElementById('username').value;
            const password = document.getElementById('password').value;
            const phoneNumber = document.getElementById('phoneNumber').value;
            const messageElement = document.getElementById('message');

            let validationResults = validateInput(username, password, phoneNumber);

            if (username in registeredUsers) {
                messageElement.textContent = "Username already exists. Please choose a different username.";
                messageElement.classList.add('error');
                messageElement.classList.remove('success');
            } else if (validationResults.login_successful) {
                registeredUsers[username] = {
                    password: password,
                    phoneNumber: phoneNumber
                };
                messageElement.textContent = "Registration successful!";
                messageElement.classList.add('success');
                messageElement.classList.remove('error');
            } else {
                let message = "";
                if (!validationResults.username) {
                    message += "Username is not correctly formatted, please ensure that your username contains an underscore and is no more than five characters in length. ";
                }
                if (!validationResults.password) {
                    message += "Password is not correctly formatted: please ensure the password contains at least eight characters, a capital letter, a number, and a special character. ";
                }
                if (!validationResults.cell_phone) {
                    message += "Cell phone number is not correctly formatted, please ensure it starts with +27 and has 11 digits in total.";
                }
                messageElement.textContent = message;
                messageElement.classList.add('error');
                messageElement.classList.remove('success');
            }

            console.log(validateInput("a_b", "P@ssw0rd123", "+27831234567"));
            console.log(validateInput("ab", "password", "0831234567"));
            console.log(validateInput("kyl_1", "Ch&&sec.ke991", "+27838968976"));
            console.log(validateInput("kyle!!!!!!", "2.0.0"));
        });
    </
