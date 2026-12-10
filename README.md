<img width="1696" height="1696" alt="SA&#39;EEDIY INT SCH NEW" src="https://github.com/user-attachments/assets/bc09cd62-f488-4c01-9477-a634556424b1" />
# Sa-eediy-International-School

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Sa'eediy International School - Quality Education, Islamic Values, Bright Future.">
    <title>Sa'eediy International School</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        :root {
            --green: #006b43;
            --dark-green: #004d32;
            --light-green: #8bc34a;
            --orange: #f7941d;
            --white: #ffffff;
            --light: #f3f9f1;
        }

        body {
            font-family: Arial, sans-serif;
            background: var(--white);
            color: #333;
            line-height: 1.6;
        }

        /* HEADER */
        header {
            background: var(--white);
            padding: 12px 7%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px #00000015;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo-area img {
            width: 65px;
            height: 65px;
            object-fit: contain;
        }

        .logo-area h2 {
            color: var(--green);
            font-size: 19px;
        }

        .logo-area p {
            font-size: 11px;
            color: var(--orange);
            font-weight: bold;
        }

        nav {
            display: flex;
            align-items: center;
            gap: 22px;
        }

        nav a {
            color: var(--dark-green);
            text-decoration: none;
            font-weight: bold;
            font-size: 14px;
        }

        nav a:hover {
            color: var(--orange);
        }

        .menu-btn {
            display: none;
            background: var(--green);
            color: white;
            border: none;
            padding: 9px 13px;
            font-size: 20px;
            cursor: pointer;
        }

        /* HERO SECTION */
        .hero {
            min-height: 570px;
            padding: 80px 7%;
            display: flex;
            align-items: center;
            background:
                linear-gradient(90deg, #003e2eea, #006b43b8),
                url("classroom.jpg") center/cover no-repeat;
            color: white;
        }

        .hero-content {
            max-width: 650px;
        }

        .hero h1 {
            font-size: 48px;
            line-height: 1.2;
            margin-bottom: 18px;
        }

        .hero h1 span {
            color: #ffae32;
        }

        .hero p {
            font-size: 19px;
            margin-bottom: 25px;
        }

        .btn {
            display: inline-block;
            padding: 13px 25px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            margin: 5px;
            transition: 0.3s;
        }

        .btn-orange {
            background: var(--orange);
            color: white;
        }

        .btn-white {
            background: white;
            color: var(--green);
        }

        .btn:hover {
            transform: translateY(-4px);
        }

        /* GENERAL SECTIONS */
        section {
            padding: 65px 7%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 35px;
        }

        .section-title h2 {
            font-size: 32px;
            color: var(--green);
        }

        .section-title p {
            color: #777;
            margin-top: 8px;
        }

        /* ABOUT */
        .about {
            display: grid;
            grid-template-columns: 1fr 1fr;
            align-items: center;
            gap: 40px;
        }

        .about img {
            width: 100%;
            max-height: 420px;
            object-fit: cover;
            border-radius: 15px;
        }

        .about h2 {
            color: var(--green);
            font-size: 30px;
            margin-bottom: 15px;
        }

        .about p {
            margin-bottom: 15px;
        }

        .motto {
            color: var(--orange);
            font-weight: bold;
            font-style: italic;
        }

        /* WHY CHOOSE US */
        .features {
            background: var(--light);
        }

        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
            gap: 22px;
        }

        .feature-card {
            background: white;
            padding: 28px 20px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 4px 15px #0000000c;
            border-bottom: 4px solid var(--light-green);
            transition: 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-7px);
        }

        .feature-card .icon {
            font-size: 38px;
            margin-bottom: 12px;
        }

        .feature-card h3 {
            color: var(--green);
            margin-bottom: 10px;
        }

        /* ACADEMICS */
        .subject-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
            gap: 15px;
        }

        .subject {
            padding: 18px;
            text-align: center;
            background: var(--light);
            border-radius: 9px;
            color: var(--dark-green);
            font-weight: bold;
            border-left: 4px solid var(--orange);
        }

        /* ADMISSION */
        .admission {
            text-align: center;
            background: linear-gradient(120deg, var(--green), var(--dark-green));
            color: white;
        }

        .admission h2 {
            font-size: 34px;
            margin-bottom: 15px;
        }

        .admission p {
            max-width: 650px;
            margin: 0 auto 20px;
        }

        /* CONTACT */
        .contact {
            background: var(--light);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
            gap: 20px;
        }

        .contact-card {
            padding: 25px;
            background: white;
            border-radius: 10px;
            text-align: center;
        }

        .contact-card h3 {
            color: var(--green);
            margin-bottom: 10px;
        }

        .contact-card a {
            color: var(--green);
            text-decoration: none;
            font-weight: bold;
        }

        /* FOOTER */
        footer {
            background: var(--dark-green);
            color: white;
            text-align: center;
            padding: 30px 7%;
        }

        footer h2 {
            color: #a8df68;
        }

        footer p {
            margin-top: 8px;
            font-size: 14px;
        }

        .whatsapp {
            position: fixed;
            right: 20px;
            bottom: 20px;
            background: #25d366;
            color: white;
            padding: 14px 18px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            z-index: 100;
            box-shadow: 0 3px 12px #0003;
        }

        /* MOBILE RESPONSIVENESS */
        @media(max-width: 850px) {
            header {
                flex-wrap: wrap;
            }

            .menu-btn {
                display: block;
            }

            nav {
                display: none;
                flex-direction: column;
                width: 100%;
                padding: 20px 0;
                align-items: flex-start;
            }

            nav.active {
                display: flex;
            }

            .hero {
                min-height: 480px;
                padding: 60px 7%;
            }

            .hero h1 {
                font-size: 36px;
            }

            .about {
                grid-template-columns: 1fr;
            }
        }

        @media(max-width: 480px) {
            .logo-area h2 {
                font-size: 15px;
            }

            .logo-area img {
                width: 50px;
                height: 50px;
            }

            .hero h1 {
                font-size: 31px;
            }

            .section-title h2 {
                font-size: 26px;
            }
        }
    </style>
</head>

<body>

    <!-- HEADER -->
    <header>
        <div class="logo-area">
            <img src="logo.webp" alt="Sa'eediy School Logo">
            <div>
                <h2>SA'EEDIY</h2>
                <p>INTERNATIONAL SCHOOL</p>
            </div>
        </div>

        <button class="menu-btn" onclick="toggleMenu()">☰</button>

        <nav id="navbar">
            <a href="#home" onclick="closeMenu()">Home</a>
            <a href="#about" onclick="closeMenu()">About Us</a>
            <a href="#features" onclick="closeMenu()">Why Choose Us</a>
            <a href="#academics" onclick="closeMenu()">Academics</a>
            <a href="#admission" onclick="closeMenu()">Admission</a>
            <a href="#contact" onclick="closeMenu()">Contact</a>
        </nav>
    </header>

    <!-- HERO -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>
                Welcome to <span>SA'EEDIY</span>
                INTERNATIONAL SCHOOL
            </h1>

            <p>
                Islamic Values. Quality Education. Bright Future.
                Building smart minds, good hearts and responsible leaders.
            </p>

            <a href="#admission" class="btn btn-orange">
                Enrol Now
            </a>

            <a href="#about" class="btn btn-white">
                Learn More
            </a>
        </div>
    </section>

    <!-- ABOUT -->
    <section id="about">
        <div class="about">
            <img src="classroom.jpg" alt="Students learning at Sa'eediy International School">

            <div>
                <h2>About Our School</h2>

                <p>
                    Sa'eediy International School is committed to providing
                    quality primary education in an Islamic environment.
                    We aim to develop children academically, morally,
                    socially and intellectually.
                </p>

                <p>
                    Our school provides a safe and supportive environment
                    where every child is encouraged to learn, grow and excel.
                </p>

                <p class="motto">
                    Knowledge Inspires Excellence.
                </p>
            </div>
        </div>
    </section>

    <!-- WHY CHOOSE US -->
    <section class="features" id="features">
        <div class="section-title">
            <h2>Why Choose Us?</h2>
            <p>Giving your child the best start in life.</p>
        </div>

        <div class="feature-grid">

            <div class="feature-card">
                <div class="icon">📖</div>
                <h3>Qur'an & Islamic Moral Education</h3>
                <p>Building good character and Islamic values from an early age.</p>
            </div>

            <div class="feature-card">
                <div class="icon">🎓</div>
                <h3>Qualified and Caring Teachers</h3>
                <p>Dedicated teachers committed to every child's growth and success.</p>
            </div>

            <div class="feature-card">
                <div class="icon">🛡️</div>
                <h3>Safe Learning Environment</h3>
                <p>A peaceful and secure place for children to learn and grow.</p>
            </div>

            <div class="feature-card">
                <div class="icon">👨‍👩‍👧‍👦</div>
                <h3>Small Class Size</h3>
                <p>Every child matters. We encourage individual attention.</p>
            </div>

            <div class="feature-card">
                <div class="icon">⭐</div>
                <h3>Balanced Academic Development</h3>
                <p>Developing smart minds and good hearts.</p>
            </div>

        </div>
    </section>

    <!-- ACADEMICS -->
    <section id="academics">
        <div class="section-title">
            <h2>Our Academic Subjects</h2>
            <p>Learning today, leading tomorrow.</p>
        </div>

        <div class="subject-grid">
            <div class="subject">Mathematics</div>
            <div class="subject">English Language</div>
            <div class="subject">Basic Science</div>
            <div class="subject">Computer Studies</div>
            <div class="subject">Arabic Studies</div>
            <div class="subject">Islamic Religious Studies</div>
            <div class="subject">Yoruba Language</div>
            <div class="subject">Nigerian History</div>
            <div class="subject">Physical & Health Education</div>
            <div class="subject">Creative Arts</div>
            <div class="subject">Social Habits</div>
            <div class="subject">Literacy & Numeracy</div>
        </div>
    </section>

    <!-- ADMISSION -->
    <section class="admission" id="admission">
        <h2>Admission Is Open!</h2>

        <p>
            Give your child the opportunity to receive quality education,
            develop good morals and build a brighter future.
            Join the Sa'eediy International School family today.
        </p>

        <a href="https://wa.me/2348033439539"
           class="btn btn-orange">
            Apply Through WhatsApp
        </a>
    </section>

    <!-- CONTACT -->
    <section class="contact" id="contact">
        <div class="section-title">
            <h2>Contact Us</h2>
            <p>We are always happy to hear from you.</p>
        </div>

        <div class="contact-grid">

            <div class="contact-card">
                <h3>📍 Our Location</h3>
                <p>
                    Otete Town, Olowotedo,
                    Owode, Ogun State, Nigeria.
                </p>
            </div>

            <div class="contact-card">
                <h3>📞 Phone Numbers</h3>
                <p>
                    <a href="tel:08033439539">08033439539</a><br>
                    <a href="tel:08039249036">08039249036</a>
                </p>
            </div>

            <div class="contact-card">
                <h3>💬 WhatsApp</h3>
                <p>
                    <a href="https://wa.me/2348033439539">
                        Chat With Us
                    </a>
                </p>
            </div>

        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <h2>SA'EEDIY INTERNATIONAL SCHOOL</h2>

        <p>Knowledge Inspires Excellence</p>

        <p>LEARN • GROW • EXCEL</p>

        <p>
            Together for a brighter future.
        </p>

        <p>
            &copy; <span id="year"></span>
            Sa'eediy International School.
            All Rights Reserved.
        </p>
    </footer>

    <!-- WHATSAPP FLOATING BUTTON -->
    <a class="whatsapp"
       href="https://wa.me/2348033439539"
       target="_blank">
        WhatsApp
    </a>

    <script>
        function toggleMenu() {
            document.getElementById("navbar").classList.toggle("active");
        }

        function closeMenu() {
            document.getElementById("navbar").classList.remove("active");
        }

        document.getElementById("year").textContent =
            new Date().getFullYear();
    </script>

</body>
</html>
