<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Send Picture for Printing</title>
<style>
  /* Body Background */
  body {
    font-family: 'Arial', sans-serif;
    background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    padding: 10px;
  }

  /* Container with simple neon border animation */
  .container {
    background: rgba(0,0,0,0.85);
    padding: 20px;
    border-radius: 20px;
    width: 100%;
    max-width: 400px;
    text-align: center;
    color: #fff;
    border: 4px solid;
    border-image: linear-gradient(45deg, #00ffff, #ff00ff, #ff0000, #00ff00) 1;
    animation: neonBorder 3s linear infinite;
    box-sizing: border-box;
  }

  @keyframes neonBorder {
    0% {border-image: linear-gradient(45deg, #00ffff, #ff00ff, #ff0000, #00ff00) 1;}
    25% {border-image: linear-gradient(90deg, #00ffff, #ff00ff, #ff0000, #00ff00) 1;}
    50% {border-image: linear-gradient(135deg, #00ffff, #ff00ff, #ff0000, #00ff00) 1;}
    75% {border-image: linear-gradient(180deg, #00ffff, #ff00ff, #ff0000, #00ff00) 1;}
    100% {border-image: linear-gradient(45deg, #00ffff, #ff00ff, #ff0000, #00ff00) 1;}
  }

  h2 {
    margin-bottom: 20px;
    color: #0ff;
    text-shadow: 0 0 5px #0ff;
    font-size: 1.5rem;
  }

  input, select, button {
    margin: 10px 0;
    width: 100%;
    padding: 12px;
    border-radius: 10px;
    border: 2px solid #ccc;
    font-size: 1rem;
    outline: none;
    box-sizing: border-box;
    transition: 0.3s;
  }

  input:focus, select:focus {
    border-color: #0ff;
    box-shadow: 0 0 10px #0ff inset;
  }

  button {
    background: #0ff;
    color: #000;
    font-weight: bold;
    border: none;
    cursor: pointer;
    transition: 0.3s;
  }

  button:hover {
    background: #ff00ff;
    color: #fff;
  }

  img {
    margin-top: 15px;
    max-width: 100%;
    height: auto;
    border-radius: 15px;
    display: none;
    border: 3px solid #0ff;
    box-shadow: 0 0 15px #0ff;
  }

  #status {
    margin-top: 15px;
    color: #0ff;
    font-weight: bold;
  }

  /* Mobile-friendly text */
  @media (max-width: 500px) {
    h2 {
      font-size: 1.3rem;
    }

    input, select, button {
      font-size: 0.95rem;
      padding: 10px;
    }
  }
</style>
</head>
<body>

<div class="container">
  <h2>Send Picture for Printing</h2>

  <input type="text" id="name" placeholder="Your Name" required>
  <input type="number" id="quantity" placeholder="Quantity" min="1" required>
  <select id="size" required>
    <option value="">Select Size</option>
    <option value="Wallet">Wallet</option>
    <option value="4x6">4x6</option>
    <option value="5x7">5x7</option>
    <option value="A4">A4</option>
  </select>

  <input type="file" id="fileInput" accept="image/*" required>
  <img id="preview" alt="Image Preview">

  <button onclick="sendImage()">Send</button>
  <p id="status"></p>
</div>

<!-- EmailJS SDK -->
<script src="https://cdn.jsdelivr.net/npm/emailjs-com@3/dist/email.min.js"></script>
<script>
emailjs.init("YOUR_USER_ID"); // <-- Palitan ng EmailJS User ID

const fileInput = document.getElementById("fileInput");
const preview = document.getElementById("preview");
const status = document.getElementById("status");

// Preview image before sending
fileInput.addEventListener("change", () => {
  const file = fileInput.files[0];
  if(file){
    const reader = new FileReader();
    reader.onload = () => {
      preview.src = reader.result;
      preview.style.display = "block";
    }
    reader.readAsDataURL(file);
    status.innerText = "";
  } else {
    preview.style.display = "none";
  }
});

// Send function
function sendImage(){
  const name = document.getElementById("name").value;
  const quantity = document.getElementById("quantity").value;
  const size = document.getElementById("size").value;
  const file = fileInput.files[0];

  if(!name || !quantity || !size || !file){
    alert("Please complete all fields and select an image!");
    return;
  }

  const reader = new FileReader();
  reader.onload = function(){
    const imageData = reader.result;

    const templateParams = {
      name: name,
      time: new Date().toLocaleString(),
      message: `Quantity: ${quantity}, Size: ${size}`,
      image: imageData
    };

    emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
      .then(function(response) {
         status.innerText = "✅ Image sent successfully!";
      }, function(error) {
         status.innerText = "❌ Failed to send. Try again.";
         console.error(error);
      });
  };
  reader.readAsDataURL(file);
}
</script>

</body>
</html>
