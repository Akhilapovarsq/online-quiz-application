
const questions = [
    {
        question: "What does HTML stand for?",
        answers: [
            { text: "Hyper Text Markup Language", correct: true },
            { text: "High Text Machine Language", correct: false },
            { text: "Hyper Tool Multi Language", correct: false },
            { text: "Home Text Markup Language", correct: false }
        ]
    },
    {
        question: "Which language is used for styling web pages?",
        answers: [
            { text: "HTML", correct: false },
            { text: "CSS", correct: true },
            { text: "Python", correct: false },
            { text: "Java", correct: false }
        ]
    },
    {
        question: "Which language adds interactivity to websites?",
        answers: [
            { text: "CSS", correct: false },
            { text: "HTML", correct: false },
            { text: "JavaScript", correct: true },
            { text: "SQL", correct: false }
        ]
    },
    {
        question: "Which symbol is used for comments in JavaScript?",
        answers: [
            { text: "<!-- -->", correct: false },
            { text: "//", correct: true },
            { text: "**", correct: false },
            { text: "##", correct: false }
        ]
    },
    {
        question: "Which company developed JavaScript?",
        answers: [
            { text: "Microsoft", correct: false },
            { text: "Google", correct: false },
            { text: "Netscape", correct: true },
            { text: "Apple", correct: false }
        ]
    }
];

const questionElement = document.getElementById("question");
const answerButtons = document.getElementById("answerButtons");
const nextBtn = document.getElementById("nextBtn");
const quizBox = document.getElementById("quizBox");
const resultBox = document.getElementById("resultBox");

let currentQuestionIndex = 0;
let score = 0;
let timeLeft = 15;
let timerInterval;

function startQuiz() {
    currentQuestionIndex = 0;
    score = 0;
    quizBox.style.display = "block";
    resultBox.style.display = "none";
    showQuestion();
}

function showQuestion() {
    resetState();

    let currentQuestion = questions[currentQuestionIndex];

    document.getElementById("questionNumber").innerText =
        `Question ${currentQuestionIndex + 1} of ${questions.length}`;

    questionElement.innerText = currentQuestion.question;

    document.getElementById("progressBar").style.width =
        `${(currentQuestionIndex / questions.length) * 100}%`;

    currentQuestion.answers.forEach(answer => {
        const button = document.createElement("button");
        button.innerText = answer.text;

        if (answer.correct) {
            button.dataset.correct = "true";
        }

        button.addEventListener("click", selectAnswer);
        answerButtons.appendChild(button);
    });

    startTimer();
}

function resetState() {
    clearInterval(timerInterval);
    nextBtn.style.display = "none";
    answerButtons.innerHTML = "";
    timeLeft = 15;
    document.getElementById("timer").innerText = "Time: 15s";
}

function startTimer() {
    timerInterval = setInterval(() => {
        timeLeft--;

        document.getElementById("timer").innerText =
            `Time: ${timeLeft}s`;

        if (timeLeft <= 0) {
            clearInterval(timerInterval);
            Array.from(answerButtons.children).forEach(button => {
                button.disabled = true;

                if (button.dataset.correct === "true") {
                    button.classList.add("correct");
                }
            });

            nextBtn.style.display = "inline-block";
        }
    }, 1000);
}

function selectAnswer(e) {
    clearInterval(timerInterval);

    const selectedButton = e.target;
    const correct = selectedButton.dataset.correct === "true";

    if (correct) {
        selectedButton.classList.add("correct");
        score++;
    } else {
        selectedButton.classList.add("wrong");
    }

    Array.from(answerButtons.children).forEach(button => {
        button.disabled = true;

        if (button.dataset.correct === "true") {
            button.classList.add("correct");
        }
    });

    nextBtn.style.display = "inline-block";
}

nextBtn.addEventListener("click", () => {
    currentQuestionIndex++;

    if (currentQuestionIndex < questions.length) {
        showQuestion();
    } else {
        showResult();
    }
});

function showResult() {
    clearInterval(timerInterval);

    quizBox.style.display = "none";
    resultBox.style.display = "block";

    document.getElementById("progressBar").style.width = "100%";

    document.getElementById("scoreText").innerText =
        `Your Score: ${score} / ${questions.length}`;

    document.getElementById("message").innerText =
        score >= 4 ? "Excellent Performance!" :
        score >= 3 ? "Good Job!" : "Keep Practicing!";
}

function restartQuiz() {
    startQuiz();
}

startQuiz();
