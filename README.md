<!DOCTYPE html>
  <head>
    <tittle>student question form
    </tittle>
    <style>
      body{
        font-family: Arial;
        text-align: center;
      }
      h1{
        color: black;
      }
      input{
        padding: 8px;
      }
      select {
        padding: 8px;
      }
      button {
        padding: 10px 20px;
      }
    </style>
  </head>
  <body style="background-color:gold">
    <h1>student question form</h1>
    <p>fill in the form to ask a question</p>
    <h2>About you</h2>
    <form>
      <lable>Name:</lable>
  <input type="text"  placeholder ="Enter your  name" required>
      <br><br>
    <lable> subject:</lable>
    <select>
      <option>Mathematics</option>
    <option>science</option>
      <option>technology</option>
    </select>
      <br><br>
      <lable>Explanation level:</lable>
      <select>
        <option></option>
        <option>Beginner</option>
        <option>Advance</option>
         </select>
      <br><br>
      <button type="submit">submit </button>
    </form>
    </form>
    <h2>Your Question</h2>
    <label>Your Question:</label>
    <input type="text" placeholder="Type your question here">
    <br><br>
    <h2>LearnAI Answer</h2>
    <p id="demo">Answer will appear here</p>
  </body>
</html>
