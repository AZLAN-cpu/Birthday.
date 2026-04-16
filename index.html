<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Surprise</title>
    <style>
        body {
            margin: 0; padding: 0;
            font-family: 'Segoe UI', Roboto, sans-serif;
            background-color: #2d0b5a; 
            color: white;
            display: flex; justify-content: center; align-items: center;
            height: 100vh; overflow: hidden;
        }

        /* Passcode Page */
        #lock-screen {
            text-align: center; background: rgba(255, 255, 255, 0.1);
            padding: 30px; border-radius: 25px;
            backdrop-filter: blur(10px); border: 2px solid #ffd700;
            width: 80%; max-width: 300px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .shake { animation: shake 0.4s; }
        @keyframes shake {
            0%, 100% {transform: translateX(0);}
            25% {transform: translateX(-10px);}
            75% {transform: translateX(10px);}
        }

        h2 { color: #ffd700; margin-bottom: 20px; font-size: 1.5rem; }
        input {
            width: 90%; padding: 15px; margin-bottom: 20px;
            border-radius: 10px; border: none;
            font-size: 1.2rem; text-align: center;
            background-color: white; color: black;
        }
        button {
            background: #ffd700; color: #2d0b5a; border: none;
            padding: 15px 30px; font-weight: bold;
            border-radius: 10px; font-size: 1.1rem;
            cursor: pointer; width: 100%;
        }

        /* The Secret Page */
        #content { display: none; text-align: center; width: 100%; height: 100vh; overflow-y: auto; padding-top: 20px;}

        /* Photo Slideshow */
        .slideshow-container {
            width: 90%; max-width: 400px; height: 350px;
            margin: 20px auto; position: relative;
            border: 5px solid #ffd700; border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5); overflow: hidden;
        }
        .mySlides { display: none; width: 100%; height: 100%; object-fit: cover; }

        .fade { animation: fadeEffect 1.5s; }
        @keyframes fadeEffect { from {opacity: .4} to {opacity: 1} }

        /* The Birthday Popup Modal */
        .modal {
            display: none; position: fixed; z-index: 100;
            left: 0; top: 0; width: 100%; height: 100%;
            background-color: rgba(0,0,0,0.8);
            backdrop-filter: blur(8px);
            justify-content: center; align-items: center;
        }
        .modal-content {
            background-color: #fff; color: #2d0b5a;
            padding: 40px; border-radius: 30px;
            border: 5px solid #ffd700; text-align: center;
            width: 75%; max-width: 300px;
            animation: popIn 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        @keyframes popIn { 0% { transform: scale(0); } 100% { transform: scale(1); } }

        .close-modal {
            background: #2d0b5a; color: white; border: none;
            padding: 12px 25px; border-radius: 10px;
            margin-top: 20px; font-weight: bold;
        }
        .hidden { display: none !important; }
    </style>
</head>
<body>

    <div id="lock-screen">
        <h2>🔒 Secret Access</h2>
        <input type="number" id="passcode" placeholder="Enter 4-Digit Code" inputmode="numeric">
        <button onclick="unlock()">ENTER</button>
    </div>

    <div id="content">
        <h1 style="color: #ffd700; text-shadow: 2px 2px 4px rgba(0,0,0,0.5);">Memories for You ✨</h1>
        
        <div class="slideshow-container">
            <img src="https://via.placeholder.com/400x500?text=Photo+1" class="mySlides fade">
            <img src="https://via.placeholder.com/400x500?text=Photo+2" class="mySlides fade">
            <img src="https://via.placeholder.com/400x500?text=Photo+3" class="mySlides fade">
        </div>

        <div style="background: rgba(255,255,255,0.15); padding: 25px; border-radius: 20px; width: 85%; margin: 20px auto; border: 1px solid #ffd700;">
            <h3 style="color: #ffd700;">Happy Birthday!</h3>
            <p>Every moment shared is a treasure. Hope you have a wonderful day filled with joy and surprises!</p>
        </div>
    </div>

    <div id="birthdayModal" class="modal">
        <div class="modal-content">
            <h1 style="font-size: 3.5rem; margin: 0;">🎂</h1>
            <h2 style="color: #2d0b5a; margin: 10px 0;">HAPPY BIRTHDAY!</h2>
            <p>Ready to see something special?</p>
            <button class="close-modal" onclick="closeModal()">VIEW MEMORIES</button>
        </div>
    </div>

    <script>
        function unlock() {
            const pin = document.getElementById('passcode').value;
            const lockBox = document.getElementById('lock-screen');
            
            // THE NEW PASSCODE
            if(pin === '2510') {
                lockBox.classList.add('hidden');
                document.getElementById('content').style.display = 'block';
                document.body.style.overflow = 'auto'; 
                openModal();
                showSlides();
            } else {
                lockBox.classList.remove('shake');
                void lockBox.offsetWidth; // Reset animation
                lockBox.classList.add('shake');
                document.getElementById('passcode').value = "";
            }
        }

        function openModal() { document.getElementById('birthdayModal').style.display = 'flex'; }
        function closeModal() { document.getElementById('birthdayModal').style.display = 'none'; }

        let slideIndex = 0;
        function showSlides() {
            let slides = document.getElementsByClassName("mySlides");
            for (let i = 0; i < slides.length; i++) { slides[i].style.display = "none"; }
            slideIndex++;
            if (slideIndex > slides.length) {slideIndex = 1}
            slides[slideIndex-1].style.display = "block";
            setTimeout(showSlides, 3500); // Transitions every 3.5 seconds
        }
    </script>
</body>
</html>
