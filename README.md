<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🧠 Quiz Maker</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: #eef2f3;
      margin: 0;
      padding: 0;
    }

    .container {
      width: 90%;
      max-width: 800px;
      margin: 40px auto;
      background: #fff;
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    }

    h1 {
      text-align: center;
      color: #333;
    }

    form {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
      margin-bottom: 20px;
    }

    input {
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    button {
      padding: 12px;
      border: none;
      background-color: #007bff;
      color: white;
      font-weight: bold;
      border-radius: 5px;
      cursor: pointer;
    }

    button:hover {
      background-color: #0056b3;
    }

    .quiz-container {
      margin-top: 30px;
    }

    .quiz-question {
      margin-bottom: 30px;
      padding: 20px;
      border-radius: 10px;
      background-color: #f9f9f9;
    }

    .quiz-question img {
      max-width: 100%;
      border-radius: 8px;
      margin-top: 10px;
    }

    .options button {
      display: block;
      margin: 10px 0;
      width: 100%;
      text-align: left;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>🧠 Quiz Maker</h1>
    <form id="quiz-form">
      <input type="text" id="question" placeholder="Enter question" required>
      <input type="text" id="optionA" placeholder="Option A" required>
      <input type="text" id="optionB" placeholder="Option B" required>
      <input type="text" id="optionC" placeholder="Option C" required>
      <input type="text" id="optionD" placeholder="Option D" required>
      <input type="text" id="correct" placeholder="Correct Option (A, B, C, or D)" required>
      <input type="url" id="image" placeholder="Image URL (optional)">
      <button type="submit">Add Question</button>
    </form>
    <button id="start-quiz-btn">▶️ Start Quiz</button>
    <div id="quiz-container"></div>
  </div>

  <script>
    const form = document.getElementById('quiz-form');
    const quizContainer = document.getElementById('quiz-container');
    const startBtn = document.getElementById('start-quiz-btn');
    let questions = [];

    form.addEventListener('submit', function (e) {
      e.preventDefault();

      const question = document.getElementById('question').value;
      const optionA = document.getElementById('optionA').value;
      const optionB = document.getElementById('optionB').value;
      const optionC = document.getElementById('optionC').value;
      const optionD = document.getElementById('optionD').value;
      const correct = document.getElementById('correct').value.toUpperCase();
      const image = document.getElementById('image').value;

      questions.push({
        question,
        options: { A: optionA, B: optionB, C: optionC, D: optionD },
        correct,
        image
      });

      form.reset();
      alert('Question added!');
    });

    startBtn.addEventListener('click', function () {
      if (questions.length === 0) {
        alert("Add at least one question first.");
        return;
      }

      quizContainer.innerHTML = '';
      let score = 0;

      questions.forEach((q, index) => {
        const qDiv = document.createElement('div');
        qDiv.className = 'quiz-question';

        let html = `<h3>Q${index + 1}: ${q.question}</h3>`;
        if (q.image) {
          html += `<img src="${q.image}" alt="question image" />`;
        }

        html += `<div class="options">`;

        for (let key in q.options) {
          html += `<button onclick="checkAnswer(this, '${q.correct}', ${index})">${key}: ${q.options[key]}</button>`;
        }

        html += `</div>`;
        qDiv.innerHTML = html;
        quizContainer.appendChild(qDiv);
      });
    });

    function checkAnswer(button, correct, index) {
      const parent = button.parentElement;
      const buttons = parent.querySelectorAll('button');
      buttons.forEach(btn => {
        btn.disabled = true;
        if (btn.textContent.startsWith(correct)) {
          btn.style.backgroundColor = 'green';
          btn.style.color = 'white';
        } else {
          btn.style.backgroundColor = 'red';
          btn.style.color = 'white';
        }
      });

      if (button.textContent.startsWith(correct)) {
        alert('✅ Correct!');
      } else {
        alert('❌ Wrong. Try the next one!');
      }
    }
  </script>
</body>
</html>
