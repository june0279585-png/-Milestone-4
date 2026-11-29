<section class="contact-section">

    <h1>Contact Me</h1>

    <form id="contactForm" novalidate>

        <label for="name">Name:</label>
        <input type="text" id="name" required>
        <span class="error" id="nameError"></span>

        <label for="email">Email:</label>
        <input type="email" id="email" required>
        <span class="error" id="emailError"></span>

        <label for="message">Message:</label>
        <textarea id="message" required></textarea>
        <span class="error" id="messageError"></span>

        <button type="submit">Send Message</button>

        <p id="formStatus" role="status" aria-live="polite"></p>

    </form>

</section>
/* Navigation */

.nav-menu {
    display: flex;
    gap: 20px;
}

#menuButton {
    display: none;
    padding: 10px;
    cursor: pointer;
}

/* Contact form */

.contact-section {
    max-width: 500px;
    margin: 30px auto;
    padding: 20px;
}

input, textarea {
    display: block;
    width: 100%;
    padding: 12px;
    margin: 8px 0 15px;
    border: 1px solid #999;
    border-radius: 5px;
}

input:focus, textarea:focus {
    outline: 2px solid #2878b5;
}

.error {
    color: #c62828;
    display: block;
    margin-bottom: 10px;
}

input[aria-invalid="true"],
textarea[aria-invalid="true"] {
    border: 2px solid #c62828;
}

button {
    padding: 12px 20px;
    cursor: pointer;
    background-color: #2878b5;
    color: white;
    border: none;
    border-radius: 5px;
}

/* Mobile layout */

@media (max-width: 768px) {
    #menuButton {
        display: block;
    }

    .nav-menu {
        display: none;
        flex-direction: column;
    }

    .nav-menu.show {
        display: flex;
    }
}// DOM INTERACTION: Mobile navigation

const menuButton = document.querySelector("#menuButton");
const mainNav = document.querySelector("#mainNav");

menuButton.addEventListener("click", function() {

    mainNav.classList.toggle("show");

    const isOpen = mainNav.classList.contains("show");

    menuButton.setAttribute("aria-expanded", isOpen);

});


// FORM VALIDATION

const contactForm = document.querySelector("#contactForm");

if (contactForm) {

    const fields = [
        {
            input: document.querySelector("#name"),
            error: document.querySelector("#nameError"),
            message: "Please enter your name."
        },
        {
            input: document.querySelector("#email"),
            error: document.querySelector("#emailError"),
            message: "Please enter a valid email address."
        },
        {
            input: document.querySelector("#message"),
            error: document.querySelector("#messageError"),
            message: "Please enter a message."
        }
    ];

    function validateField(field) {

        let message = "";

        if (field.input.value.trim() === "") {
            message = field.message;
        } else if (
            field.input.type === "email" &&
            !field.input.validity.valid
        ) {
            message = "Please enter a valid email address.";
        }

        field.error.textContent = message;

        field.input.setAttribute(
            "aria-invalid",
            message ? "true" : "false"
        );

        return message === "";
    }

    // Clear errors when the user corrects a field

    fields.forEach(function(field) {

        field.input.addEventListener("input", function() {
            validateField(field);
        });

    });

    // Check form when submitted

    contactForm.addEventListener("submit", function(event) {

        event.preventDefault();

        let formIsValid = true;

        fields.forEach(function(field) {

            if (!validateField(field)) {
                formIsValid = false;
            }

        });

        const status = document.querySelector("#formStatus");

        if (formIsValid) {

            status.textContent = "Your form is valid! Thank you for contacting me.";

            contactForm.reset();

            fields.forEach(function(field) {
                field.error.textContent = "";
                field.input.setAttribute("aria-invalid", "false");
            });

        } else {

            status.textContent = "Please correct the errors above.";

        }

    });

}