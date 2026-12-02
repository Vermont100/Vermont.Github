
<style>
/* CONTACT SECTION */
#contact {
    background: #111111;
    color: #f5f5f5;
    padding: 90px 8%;
    font-family: Arial, sans-serif;
}

#contact .contact-container {
    max-width: 850px;
    margin: auto;
}

#contact h2 {
    font-size: 38px;
    margin-bottom: 12px;
    letter-spacing: -1px;
}

#contact .line {
    width: 65px;
    height: 3px;
    background: #a88b70;
    margin-bottom: 35px;
}

#contact .card {
    background: #1c1c1c;
    border: 1px solid #38332e;
    border-radius: 14px;
    padding: 35px;
}

#contact p {
    color: #c5c5c5;
    margin: 18px 0;
    font-size: 15px;
}

#contact b {
    color: #ffffff;
}

#contact a {
    color: #b89b7c;
    text-decoration: none;
    transition: 0.3s;
}

#contact a:hover {
    color: #ffffff;
}

#contact form {
    display: flex;
    flex-direction: column;
    gap: 15px;
    margin-top: 30px;
}

#contact input,
#contact textarea {
    width: 100%;
    box-sizing: border-box;
    padding: 15px;
    background: #252525;
    border: 1px solid #44403b;
    border-radius: 8px;
    color: white;
    font-size: 14px;
    outline: none;
}

#contact input:focus,
#contact textarea:focus {
    border-color: #a88b70;
}

#contact textarea {
    resize: vertical;
}

#contact button {
    background: #a88b70;
    color: #111111;
    border: none;
    padding: 15px;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

#contact button:hover {
    background: #d0b69b;
    transform: translateY(-2px);
}

@media (max-width: 600px) {
    #contact {
        padding: 60px 6%;
    }

    #contact .card {
        padding: 22px;
    }

    #contact h2 {
        font-size: 30px;
    }
}
</style>

<section id="contact">
    <div class="contact-container">
        <h2>Contact Me</h2>
        <div class="line"></div>

        <div class="card">
            <p><b>Email:</b>
                <a href="mailto:aisat.apostol241777@gmail.com">
                    aisat.apostol241777@gmail.com
                </a>
            </p>

            <p><b>Facebook:</b>
                <a href="https://www.facebook.com/share/1Dqe7WjT41/?mibextid=wwXIfr" target="_blank" rel="noopener">
                    Vermont Apostol
                </a>
            </p>

            <p><b>Instagram:</b>
                <a href="https://instagram.com/thekidnamedvem" target="_blank" rel="noopener">
                    @thekidnamedvem
                </a>
            </p>

            <form action="mailto:aisat.apostol241777@gmail.com"
                  method="post" enctype="text/plain">

                <input name="Name" placeholder="Your Name" required>

                <input name="Email" type="email"
                       placeholder="Your Email" required>

                <textarea name="Message" rows="4"
                          placeholder="Write your message..." required></textarea>

                <button type="submit">Send Message ↗</button>
            </form>
        </div>
    </div>
</section>
