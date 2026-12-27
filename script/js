/* ==========================================================================
   Shared JavaScript & jQuery - BCSL504 Web Technology Lab (Assignment 1)
   Author: Savitri Mallappa Hombale
   ========================================================================== */

$(document).ready(function () {
  /* ------------------------------------------------------------------------
     1. Mobile Menu Toggle (runs on every page)
     ------------------------------------------------------------------------ */
  $("#menu-toggle").on("click", function () {
    var $button = $(this);
    var $nav = $("#main-nav");

    // Stop any queued animation and smoothly toggle the navigation menu
    $nav.stop(true, true).slideToggle(200, function () {
      var isVisible = $nav.is(":visible");
      // Update accessibility attribute to match actual open/closed state
      $button.attr("aria-expanded", String(isVisible));
    });
  });

  // Reset mobile inline styles if the user resizes back to desktop width
  $(window).on("resize", function () {
    if ($(window).width() > 768) {
      $("#main-nav").removeAttr("style");
      $("#menu-toggle").attr("aria-expanded", "false");
    }
  });

  /* ------------------------------------------------------------------------
     2. Resume Page: Show/Hide Sections and Print Button
     ------------------------------------------------------------------------ */
  $(".toggle-btn").on("click", function () {
    var $button = $(this);
    var $section = $button.closest(".resume-section");
    var $content = $section.find(".section-content");

    // Stop any queued animation and toggle visibility of the clicked section
    $content.stop(true, true).slideToggle(200, function () {
      var isVisible = $content.is(":visible");
      $button.text(isVisible ? "Hide" : "Show");
      $button.attr("aria-expanded", String(isVisible));
    });
  });

  // Print the resume using the browser's built-in print dialog
  $("#print-btn").on("click", function () {
    window.print();
  });

  /* ------------------------------------------------------------------------
     3. Contact Page: Form Validation (no backend server)
     ------------------------------------------------------------------------ */
  $("#contact-form").on("submit", function (event) {
    // Stop the browser from reloading the page on submit
    event.preventDefault();

    // Read and trim values entered by the user
    var name = $.trim($("#name").val());
    var email = $.trim($("#email").val());
    var message = $.trim($("#message").val());

    // Simple regular expression to check basic email structure
    var emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    var isValid = true;

    // Clear previous error messages and styles before re-checking
    $(".error-msg").text("");
    $(".form-control").removeClass("input-error");
    $("#form-status")
      .removeClass("status-error status-success")
      .hide()
      .text("");

    // Check Name field
    if (name === "") {
      $("#name-error").text("Please enter your full name.");
      $("#name").addClass("input-error");
      isValid = false;
    } else if (name.length < 2) {
      $("#name-error").text("Name must be at least 2 characters long.");
      $("#name").addClass("input-error");
      isValid = false;
    }

    // Check Email field
    if (email === "") {
      $("#email-error").text("Please enter your email address.");
      $("#email").addClass("input-error");
      isValid = false;
    } else if (!emailPattern.test(email)) {
      $("#email-error").text("Please enter a valid email (example: name@domain.com).");
      $("#email").addClass("input-error");
      isValid = false;
    }

    // Check Message field
    if (message === "") {
      $("#message-error").text("Please enter a message.");
      $("#message").addClass("input-error");
      isValid = false;
    } else if (message.length < 10) {
      $("#message-error").text("Message must be at least 10 characters long.");
      $("#message").addClass("input-error");
      isValid = false;
    }

    // Show overall status banner based on validation result
    if (!isValid) {
      $("#form-status")
        .addClass("status-error")
        .text("Please fix the errors highlighted above before submitting.")
        .fadeIn(150);
    } else {
      $("#form-status")
        .addClass("status-success")
        .text("Details validated. Note: This static site has no server, so no message was sent.")
        .fadeIn(150);
    }
  });
});
