
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SecureTrace | Digital Safety Consultations</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f5f7fb;
  color: #17233d;
  line-height: 1.6;
}

header {
  background: #ffffff;
  padding: 18px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 12px rgba(0,0,0,0.05);
}

.logo {
  font-size: 23px;
  font-weight: bold;
  color: #102b55;
}

.logo span {
  color: #1764d8;
}

nav a {
  text-decoration: none;
  color: #253858;
  margin-left: 22px;
  font-size: 14px;
}

.hero {
  background: linear-gradient(120deg,#10294f,#174e91);
  color: white;
  padding: 90px 8%;
  text-align: center;
}

.hero h1 {
  font-size: 40px;
  max-width: 750px;
  margin: auto;
  line-height: 1.2;
}

.hero p {
  max-width: 600px;
  margin: 20px auto;
  color: #e1eaf8;
  font-size: 17px;
}

.button {
  display: inline-block;
  background: #2475e8;
  color: white;
  padding: 14px 28px;
  border-radius: 7px;
  text-decoration: none;
  font-weight: bold;
  border: none;
  cursor: pointer;
}

.button:hover {
  background: #145ac0;
}

.features {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 20px;
  padding: 55px 7%;
}

.feature {
  background: white;
  padding: 28px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 18px rgba(0,0,0,0.04);
}

.feature h3 {
  color: #143765;
  margin-bottom: 10px;
}

section.consultation {
  padding: 65px 20px;
  text-align: center;
}

.consultation h2 {
  font-size: 30px;
  margin-bottom: 10px;
}

.consultation > p {
  color: #667085;
  margin-bottom: 30px;
}

.form-container {
  background: white;
  max-width: 600px;
  margin: auto;
  padding: 30px;
  border-radius: 13px;
  text-align: left;
  box-shadow: 0 5px 25px rgba(0,0,0,0.06);
}

.form-container label {
  display: block;
  font-weight: bold;
  margin: 15px 0 7px;
}

.form-container input,
.form-container textarea,
.form-container select {
  width: 100%;
  padding: 14px;
  border: 1px solid #d8dfeb;
  border-radius: 7px;
  font-size: 15px;
  background: #fff;
}

.form-container textarea {
  min-height: 110px;
  resize: vertical;
}

.form-container button {
  width: 100%;
  margin-top: 22px;
  font-size: 16px;
}

.notice {
  font-size: 12px;
  color: #667085;
  margin-top: 15px;
}

#success {
  display: none;
  background: #e7f7ed;
  color: #176b3a;
  padding: 20px;
  border-radius: 8px;
  margin-top: 20px;
  text-align: center;
}

footer {
  background: #10294f;
  color: #dce6f4;
  text-align: center;
  padding: 28px 15px;
  font-size: 13px;
}

@media(max-width:700px) {
  nav a {
    margin-left: 8px;
    font-size: 12px;
  }

  .hero {
    padding: 70px 20px;
  }

  .hero h1 {
    font-size: 31px;
  }

  .features {
    grid-template-columns: 1fr;
    padding: 30px 20px;
  }

  .form-container {
    padding: 22px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">Secure<span>Trace</span></div>
  <nav>
    <a href="#home">Home</a>
    <a href="#services">Services</a>
    <a href="#consultation">Contact</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1>Professional Digital Safety Consultations</h1>

  <p>
    Get guidance on online safety, digital privacy
    and publicly available information through a
    professional consultation.
  </p>

  <a href="#consultation" class="button">
    Request a Consultation →
  </a>
</section>

<section class="features" id="services">

  <div class="feature">
    <h3>Digital Safety</h3>
    <p>Understand online risks and learn how to protect yourself.</p>
  </div>

  <div class="feature">
    <h3>Privacy Guidance</h3>
    <p>Get professional guidance on protecting your digital privacy.</p>
  </div>

  <div class="feature">
    <h3>Online Consultation</h3>
    <p>Submit your questions and receive follow-up by email.</p>
  </div>

</section>

<section class="consultation" id="consultation">

  <h2>Request a Consultation</h2>

  <p>
    Complete the form below and our team will
    review your request.
  </p>

  <div class="form-container">

    <form id="requestForm">

      <label>Full Name</label>
      <input type="text" required placeholder="Enter your full name">

      <label>Email Address</label>
      <input type="email" required placeholder="Enter your email">

      <label>Phone Number</label>
      <input type="tel" required placeholder="Enter your phone number">

      <label>Country</label>
      <input type="text" required placeholder="Your country">

      <label>Consultation Type</label>
      <select required>
        <option value="">Select a service</option>
        <option>Digital Safety Guidance</option>
        <option>Privacy Consultation</option>
        <option>Public Information Review</option>
        <option>Other Enquiry</option>
      </select>

      <label>Describe Your Request</label>
      <textarea required placeholder="Explain how we can assist you"></textarea>

      <label>
        <input type="checkbox" required style="width:auto">
        I confirm that my request is lawful and does not involve
        unauthorized access to another person's private account.
      </label>

      <button type="submit" class="button">
        Submit Consultation Request →
      </button>

      <p class="notice">
        Your information should be handled securely and
        used only to respond to your consultation request.
      </p>

    </form>

    <div id="success">
      <h3>Thank You!</h3>
      <p>
        Your request has been received in this demonstration.
        A working submission service will be connected before launch.
      </p>
    </div>

  </div>
</section>

<footer>
  <p>© 2026 SecureTrace. All Rights Reserved.</p>
  <p>Digital Safety • Privacy • Professional Guidance</p>
</footer>

<script>
document.getElementById("requestForm").addEventListener("submit", function(e) {
  e.preventDefault();

  document.getElementById("requestForm").style.display = "none";
  document.getElementById("success").style.display = "block";
});
</script>

</body>
</html>
