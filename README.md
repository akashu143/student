<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>User Auth Project</title>
  <style>
    body{
      font-family: Arial, sans-serif;
      background:#0f172a;
      color:#fff;
      display:flex;
      justify-content:center;
      align-items:center;
      height:100vh;
    }
    .card{
      background:#020617;
      padding:25px;
      border-radius:12px;
      width:350px;
      box-shadow:0 10px 30px rgba(0,0,0,0.5);
    }
    h2{text-align:center;margin-bottom:20px;}
    input,button{
      width:100%;
      padding:10px;
      margin:8px 0;
      border:none;
      border-radius:8px;
    }
    input{background:#020617;color:#fff;border:1px solid #334155;}
    button{background:#2563eb;color:#fff;cursor:pointer;}
    button:hover{background:#1d4ed8;}
    .link{text-align:center;margin-top:10px;cursor:pointer;color:#38bdf8;}
    .hidden{display:none;}
  </style>
</head>
<body>

<div class="card" id="registerBox">
  <h2>Register</h2>
  <input type="text" id="rname" placeholder="Full Name">
  <input type="email" id="remail" placeholder="Email">
  <input type="password" id="rpass" placeholder="Password">
  <button onclick="register()">Register</button>
  <div class="link" onclick="showLogin()">Already have an account?</div>
</div>

<div class="card hidden" id="loginBox">
  <h2>Login</h2>
  <input type="email" id="lemail" placeholder="Email">
  <input type="password" id="lpass" placeholder="Password">
  <button onclick="login()">Login</button>
  <div class="link" onclick="showRegister()">Create new account</div>
</div>

<div class="card hidden" id="profileBox">
  <h2>Profile</h2>
  <p id="pname"></p>
  <p id="pemail"></p>
  <button onclick="logout()">Logout</button>
</div>

<script>
  function showLogin(){
    registerBox.classList.add('hidden');
    loginBox.classList.remove('hidden');
  }
  function showRegister(){
    loginBox.classList.add('hidden');
    registerBox.classList.remove('hidden');
  }

  function register(){
    const name=rname.value;
    const email=remail.value;
    const pass=rpass.value;

    if(!name||!email||!pass){alert('All fields required');return;}

    localStorage.setItem('user',JSON.stringify({name,email,pass}));
    alert('Registration successful');
    showLogin();
  }

  function login(){
    const email=lemail.value;
    const pass=lpass.value;
    const user=JSON.parse(localStorage.getItem('user'));

    if(user && user.email===email && user.pass===pass){
      pname.innerText='Name: '+user.name;
      pemail.innerText='Email: '+user.email;
      loginBox.classList.add('hidden');
      profileBox.classList.remove('hidden');
    }else{
      alert('Invalid credentials');
    }
  }

  function logout(){
    profileBox.classList.add('hidden');
    loginBox.classList.remove('hidden');
  }
</script>

</body>
</html>
