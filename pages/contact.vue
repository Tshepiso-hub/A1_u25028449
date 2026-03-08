<!--Tshepiso Sekoto u25028449-->
<script setup>
   import { ref } from 'vue'

   const name = ref('')
   const message = ref('')
   const number = ref('')
   const submit = ref(false)

   function submitmessage() {
    submit.value = true    
   }
</script>

<template>
    <div>
        <h1>Contact Me</h1>

        <form class="contact" method="POST" data-netlify="true">
            
            <input type="hidden" name="form-name" value="contact">
            <input type="text" name="name" placeholder="Your Name" required>
            <input type="email" name="name" placeholder="Your Email" required>

            <textarea name="message" placeholder="Your Message"></textarea>

            <button type="submit">Submit</button>
        </form>
    </div>
</template>

<style scoped>
 .contact {
    display: flex;
    flex-direction: column;
    gap: 15px;
 }

 input, textarea {
    padding: 10px;
    border-radius: 6px;
    border: 1px solid #ccc;
 }

 button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 12px;
    border-radius: 6px;
    cursor: pointer;
 }

 button:hover {
    background: #1d4ed8;
 }
</style>