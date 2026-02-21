# Anmol-s-wifey-bday-
A beautiful bday quiz for my love 
    let currentQuestion = 0;

    // Initialize
    document.addEventListener('DOMContentLoaded', () => {
        updateQuestion();
        createHearts();
    });

    function updateQuestion() {
        const qNum = document.getElementById('qNum');
        const qText = document.getElementById('qText');
        const nextBtn = document.getElementById('nextBtn');

        // Update question number
        qNum.textContent = `Question ${currentQuestion + 1} / ${questions.length}`;

        // Add fade animation
        qText.classList.remove('fade-in');
        void qText.offsetWidth; // Trigger reflow
        qText.classList.add('fade-in');

        // Update question text
        qText.textContent = questions[currentQuestion];

        // Check if last question
        if (currentQuestion === questions.length - 1) {
            nextBtn.textContent = "Finish ❤️";
            nextBtn.onclick = finishQuiz;
        } else {
            nextBtn.textContent = "Next Question ❤️";
            nextBtn.onclick = nextQuestion;
        }
    }

    function nextQuestion() {
        if (currentQuestion < questions.length - 1) {
            currentQuestion++;
            updateQuestion();
        }
    }

    function finishQuiz() {
        const card = document.querySelector('.card');
        const header = document.querySelector('.header');
        const footer = document.querySelector('.footer');

        // Hide everything and show final message
        card.innerHTML = `
            <div style="animation: popIn 1s ease-out;">
                <h2 style="font-family: 'Dancing Script', cursive; font-size: 2.5rem; color: #d6336c; margin-bottom: 20px;">
                    I Love You Wifey! 💕
                </h2>
                <p style="font-size: 1.2rem; line-height: 1.8; color: #555; margin-bottom: 30px;">
                    Manreet, tu meri duniya hai. Har din tuje paakar main sabse lucky hoon. 
                    <br><br>
                    Tu meri har khushi ka reason hai. I promise, main hamesha tere saath rahunga, 
                    tere saath hasunga, aur tere saath roz naye memories banayunga. 
                    <br><br>
                    <strong>Happy Birthday, Mere Wifey! 🎂💖</strong>
                </p>
                <div style="font-size: 3rem; margin-top: 20px;">👩‍❤️‍👨</div>
            </div>
        `;

        header.style.display = 'none';
        footer.innerHTML = 'Forever Yours ❤️';
    }

    // Floating Hearts Animation
    function createHearts() {
        const container = document.getElementById('heartContainer');
        const heartSymbols = ['❤️', '💕', '💗', '💖', '💓'];

        setInterval(() => {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (Math.random() * 3 + 4) + 's';
            heart.style.fontSize = (Math.random() * 15 + 15) + 'px';
            
            container.appendChild(heart);

            // Remove heart after animation
            setTimeout(() => {
                heart.remove();
            }, 7000);
        }, 500);
    }
</script>
