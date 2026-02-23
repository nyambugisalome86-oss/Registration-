<!DOCTYPE html>
<html>
<head>
    <style>

    body { 
      background-color: lightblue; 
      font-family: sans-serif; 
      padding: 10px; 
    }
    
    form { 
      background: white; 
      padding: 50px; 
      max-width: 300px; 
      margin: auto; 
      border-radius: 100px; 
    }
h2
     {
      color: darkblue;
      text-align: center;
    }

    
    label
    {
      font-weight: bold;
      margin-top: 10px;
      margin-bottom: 5px;
    }
    
    input, select { 
      width: 60%; 
      margin-top: 10px; 
    }

    button { 
      width: 100%; 
      background: darkblue; 
      color: white; 
      border: none; 
      padding: 10px; 
      cursor: pointer; 
    }
  </style>
</head>
<body>

<form action="/submit-registration" method="post">
  <h2>Register Now</h2>
  <label>Full Name:</label>
  <input type="text" name="fullname" placeholder="Enter your full name" required> <br><br>

  <label>Email:</label>
  <input type="email" name="user_email" required> <br><br>

  <label>Password:</label>
  <input type="password" name="pass" required> <br><br>

  <label>Age:</label>
  <input type="number" name="age" min="1" max="120"> <br><br>

  <label>Date of Birth:</label>
  <input type="date" name="dob"> <br><br>

  <label>Gender:</label><br>
  <input type="radio" name="gender" value="male"> Male
  <input type="radio" name="gender" value="female"> Female <br><br>

  <label>Hobbies:</label><br>
  <input type="checkbox" name="hobby" value="reading"> Reading
  <input type="checkbox" name="hobby" value="coding"> Coding <br><br>

  <label>Country:</label>
  <select name="country">
    <option value="usa">USA</option>
    <option value="kenya">Kenya</option>
    <option value="uk">UK</option>
  </select> <br><br>

  <label>Profile Picture:</label>
  <input type="file" name="profile_pic"> <br><br>

  <button type="submit">Register Now</button>
</form>

</body>
</html>
