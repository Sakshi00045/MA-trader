`index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MA Trader - Premium Yarn Supplier since 2010</title>
    <meta name="description" content="MA Trader offers premium quality yarns in Palghar. Family-owned business with 10+ years of experience in textile industry.">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');
        
        :root {
            --primary: #6D4C41;
            --secondary: #8D6E63;
            --accent: #D7CCC8;
            --light: #EFEBE9;
            --dark: #3E2723;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }
        
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/29651b70-9d2b-430d-9fd6-8afee163239a.png') no-repeat center center/cover;
            height: 80vh;
        }
        
        .yarn-sample {
            transition: all 0.3s ease;
        }
        
        .yarn-sample:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        
        .contact-form input, .contact-form textarea {
            transition: all 0.3s ease;
        }
        
        .contact-form input:focus, .contact-form textarea:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 2px rgba(109, 76, 65, 0.2);
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        
        .floating {
            animation: float 3s ease-in-out infinite;
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Navigation -->
    <nav class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-6 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/ef7efcbf-e8e9-4581-89e5-a8b1c97f376e.png" alt="MA Trader logo - golden yarn skein on dark background" class="h-10 w-10 rounded-full">
                <span class="text-xl font-bold text-gray-800">MA TRADER</span>
            </div>
            <div class="hidden md:flex space-x-8">
                <a href="#home" class="text-gray-600 hover:text-amber-800 transition">Home</a>
                <a href="#about" class="text-gray-600 hover:text-amber-800 transition">About</a>
                <a href="#products" class="text-gray-600 hover:text-amber-800 transition">Products</a>
                <a href="#contact" class="text-gray-600 hover:text-amber-800 transition">Contact</a>
            </div>
            <div class="md:hidden">
                <button class="text-gray-600 focus:outline-none">
                    <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path>
                    </svg>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero flex items-center justify-center text-center text-white">
        <div class="container mx-auto px-6">
            <h1 class="text-4xl md:text-6xl font-bold mb-4">Premium Yarn Solutions</h1>
            <p class="text-xl md:text-2xl mb-8">Quality thread for every textile need since 2010</p>
            <div class="flex justify-center space-x-4">
                <a href="#products" class="bg-amber-700 hover:bg-amber-800 text-white px-6 py-3 rounded-lg font-medium transition">Our Products</a>
                <a href="#contact" class="bg-transparent hover:bg-white hover:text-amber-800 text-white border-2 border-white px-6 py-3 rounded-lg font-medium transition">Contact Us</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/8c055498-2a25-411c-bfe8-10a342823f92.png" alt="MA Trader storefront in Ganesh Nagar with yarn displays in the window" class="rounded-lg shadow-xl w-full">
                </div>
                <div class="md:w-1/2 md:pl-12">
                    <h2 class="text-3xl font-bold text-gray-800 mb-4">About MA Trader</h2>
                    <p class="text-gray-600 mb-6">Established in 2010, MA Trader has been serving the textile industry with premium quality yarns. Our family-owned business takes pride in sourcing the finest materials and providing personalized service to our clients.</p>
                    
                    <div class="bg-amber-50 p-6 rounded-lg mb-6">
                        <div class="flex items-start mb-4">
                            <div class="bg-amber-100 p-2 rounded-full mr-4">
                                <i class="fas fa-map-marker-alt text-amber-700"></i>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-800">Our Location</h3>
                                <p class="text-gray-600">Ganesh Nagar, Palghar 401404</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="bg-amber-100 p-2 rounded-full mr-4">
                                <i class="fas fa-phone-alt text-amber-700"></i>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-800">Contact</h3>
                                <p class="text-gray-600">+91 99603 63421</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="flex space-x-4">
                        <div class="bg-gray-100 p-4 text-center rounded-lg flex-1">
                            <p class="text-3xl font-bold text-amber-700">10+</p>
                            <p class="text-gray-600">Years Experience</p>
                        </div>
                        <div class="bg-gray-100 p-4 text-center rounded-lg flex-1">
                            <p class="text-3xl font-bold text-amber-700">1000+</p>
                            <p class="text-gray-600">Satisfied Customers</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products" class="py-16 bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-800 mb-2">Our Premium Yarn Collection</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">High-quality yarns for knitting, weaving, and all your textile needs</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Product 1 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md yarn-sample">
                    <div class="relative overflow-hidden h-64">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/a5e937b7-b3b3-4455-bdaf-fe6bde62f182.png" alt="Pure cotton yarn in various colors rolled into balls on wooden surface" class="w-full h-full object-cover transition duration-500 hover:scale-110">
                        <div class="absolute top-4 right-4 bg-amber-600 text-white px-3 py-1 rounded-full text-sm font-medium">Best Seller</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Premium Cotton Yarn</h3>
                        <p class="text-gray-600 mb-4">Soft, durable cotton perfect for all types of knitting and crochet projects.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-amber-700 font-bold">₹150/kg</span>
                            <button class="bg-amber-600 hover:bg-amber-700 text-white px-4 py-2 rounded-full text-sm font-medium transition">Inquire Now</button>
                        </div>
                    </div>
                </div>
                
                <!-- Product 2 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md yarn-sample">
                    <div class="relative overflow-hidden h-64">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/e3cbb1ae-f6e2-41c4-af3c-da25ff5d2c6b.png" alt="Silk yarn in golden color neatly arranged on rustic wooden table" class="w-full h-full object-cover transition duration-500 hover:scale-110">
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Luxury Silk Yarn</h3>
                        <p class="text-gray-600 mb-4">High-grade silk yarn that adds elegance to any textile creation.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-amber-700 font-bold">₹450/kg</span>
                            <button class="bg-amber-600 hover:bg-amber-700 text-white px-4 py-2 rounded-full text-sm font-medium transition">Inquire Now</button>
                        </div>
                    </div>
                </div>
                
                <!-- Product 3 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md yarn-sample">
                    <div class="relative overflow-hidden h-64">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/466db688-58e5-4c72-908d-f6c0d632bc47.png" alt="Woolen yarn in multiple natural colors arranged in circular patterns" class="w-full h-full object-cover transition duration-500 hover:scale-110">
                        <div class="absolute top-4 right-4 bg-amber-600 text-white px-3 py-1 rounded-full text-sm font-medium">New</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Natural Wool Blend</h3>
                        <p class="text-gray-600 mb-4">Warm and soft wool blend ideal for winter clothing and accessories.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-amber-700 font-bold">₹250/kg</span>
                            <button class="bg-amber-600 hover:bg-amber-700 text-white px-4 py-2 rounded-full text-sm font-medium transition">Inquire Now</button>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-12">
                <a href="#contact" class="inline-block bg-amber-600 hover:bg-amber-700 text-white px-8 py-3 rounded-lg font-medium transition">Request Full Catalog</a>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="py-16 bg-amber-700 text-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold mb-2">What Our Customers Say</h2>
                <p class="text-amber-100 max-w-2xl mx-auto">Trusted by textile manufacturers and crafters across Maharashtra</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-amber-600 p-6 rounded-lg">
                    <div class="flex items-center mb-4">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/a0f8b850-e03f-4b41-9312-134687de8fdc.png" alt="Portrait of Mrs. Sharma, owner of Mumbai Textile Mills" class="h-12 w-12 rounded-full mr-4 border-2 border-white">
                        <div>
                            <h4 class="font-bold">Mrs. Sharma</h4>
                            <p class="text-amber-100 text-sm">Mumbai Textile Mills</p>
                        </div>
                    </div>
                    <p class="text-amber-50">"MA Trader consistently provides the highest quality yarns. Their cotton is some of the best we've worked with in 20 years in the industry."</p>
                    <div class="flex mt-3 text-amber-300">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                </div>
                
                <div class="bg-amber-600 p-6 rounded-lg">
                    <div class="flex items-center mb-4">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/1fe56821-f2eb-465b-8a12-a8e004d5c987.png" alt="Portrait of Mr. Patel, owner of Gujarat Handlooms" class="h-12 w-12 rounded-full mr-4 border-2 border-white">
                        <div>
                            <h4 class="font-bold">Mr. Patel</h4>
                            <p class="text-amber-100 text-sm">Gujarat Handlooms</p>
                        </div>
                    </div>
                    <p class="text-amber-50">"Their silk yarns have significantly improved the quality of our sarees. The consistent quality and fair pricing keeps us coming back."</p>
                    <div class="flex mt-3 text-amber-300">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                </div>
                
                <div class="bg-amber-600 p-6 rounded-lg">
                    <div class="flex items-center mb-4">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/dd3b3165-691c-466a-96a1-502a98564667.png" alt="Portrait of Ms. Desai, owner of creative knitting workshop" class="h-12 w-12 rounded-full mr-4 border-2 border-white">
                        <div>
                            <h4 class="font-bold">Ms. Desai</h4>
                            <p class="text-amber-100 text-sm">Creative Knitting Workshop</p>
                        </div>
                    </div>
                    <p class="text-amber-50">"I run a small knitting business and MA Trader has been my yarn supplier for 5 years. Their customer service is exceptional."</p>
                    <div class="flex mt-3 text-amber-300">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star-half-alt"></i>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <h2 class="text-3xl font-bold text-gray-800 mb-4">Get In Touch</h2>
                    <p class="text-gray-600 mb-6">Have questions about our products? Want to place an order? Fill out the form and we'll get back to you within 24 hours.</p>
                    
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <div class="bg-amber-100 p-3 rounded-full mr-4">
                                <i class="fas fa-map-marker-alt text-amber-700"></i>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-800">Our Address</h3>
                                <p class="text-gray-600">Ganesh Nagar, Palghar 401404, Maharashtra</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="bg-amber-100 p-3 rounded-full mr-4">
                                <i class="fas fa-phone-alt text-amber-700"></i>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-800">Call Us</h3>
                                <p class="text-gray-600">+91 99603 63421</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="bg-amber-100 p-3 rounded-full mr-4">
                                <i class="fas fa-envelope text-amber-700"></i>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-800">Email Us</h3>
                                <p class="text-gray-600">inquiry@matrader.com</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="bg-amber-100 p-3 rounded-full mr-4">
                                <i class="fas fa-clock text-amber-700"></i>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-800">Opening Hours</h3>
                                <p class="text-gray-600">Monday to Saturday: 9:00 AM - 7:00 PM</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="md:w-1/2 md:pl-12">
                    <form class="contact-form bg-gray-50 p-8 rounded-lg shadow-sm">
                        <div class="mb-4">
                            <label for="name" class="block text-gray-700 font-medium mb-2">Your Name</label>
                            <input type="text" id="name" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-amber-600">
                        </div>
                        
                        <div class="mb-4">
                            <label for="email" class="block text-gray-700 font-medium mb-2">Email Address</label>
                            <input type="email" id="email" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-amber-600">
                        </div>
                        
                        <div class="mb-4">
                            <label for="phone" class="block text-gray-700 font-medium mb-2">Phone Number</label>
                            <input type="tel" id="phone" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-amber-600">
                        </div>
                        
                        <div class="mb-4">
                            <label for="message" class="block text-gray-700 font-medium mb-2">Your Message</label>
                            <textarea id="message" rows="4" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-amber-600"></textarea>
                        </div>
                        
                        <button type="submit" class="w-full bg-amber-600 hover:bg-amber-700 text-white py-3 px-4 rounded-lg font-medium transition">Send Message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Map Section -->
    <div class="h-96 w-full">
        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3765.2618849738177!2d72.85942271537992!3d19.285050951474315!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3be7b02f2bce2e55%3A0x6b8e9b7e1f4e9f2a!2sGanesh%20Nagar%2C%20Palghar%2C%20Maharashtra%20401404!5e0!3m2!1sen!2sin!4v1629794161569!5m2!1sen!2sin" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-300 py-12">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <h3 class="text-white text-lg font-semibold mb-4">MA TRADER</h3>
                    <p class="mb-4">Your trusted partner for premium quality yarns since 2010.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white transition"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i class="fab fa-whatsapp"></i></a>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-white text-lg font-semibold mb-4">Quick Links</h3>
                    <ul class="space-y-2">
                        <li><a href="#home" class="hover:text-white transition">Home</a></li>
                        <li><a href="#about" class="hover:text-white transition">About Us</a></li>
                        <li><a href="#products" class="hover:text-white transition">Products</a></li>
                        <li><a href="#contact" class="hover:text-white transition">Contact</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-white text-lg font-semibold mb-4">Products</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white transition">Cotton Yarn</a></li>
                        <li><a href="#" class="hover:text-white transition">Silk Yarn</a></li>
                        <li><a href="#" class="hover:text-white transition">Wool Yarn</a></li>
                        <li><a href="#" class="hover:text-white transition">Specialty Blends</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-white text-lg font-semibold mb-4">Newsletter</h3>
                    <p class="mb-4">Subscribe to get updates on new products and offers.</p>
                    <div class="flex">
                        <input type="email" placeholder="Your email" class="px-4 py-2 bg-gray-800 text-white rounded-l-lg focus:outline-none w-full">
                        <button class="bg-amber-600 hover:bg-amber-700 text-white px-4 py-2 rounded-r-lg transition">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </div>
                </div>
            </div>
            
            <div class="border-t border-gray-800 mt-8 pt-8 text-center">
                <p>© 2023 MA Trader. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Floating WhatsApp -->
    <div class="fixed bottom-6 right-6 z-50">
        <a href="https://wa.me/919960363421" target="_blank" class="bg-green-500 hover:bg-green-600 text-white p-4 rounded-full shadow-lg flex items-center justify-center transition floating">
            <i class="fab fa-whatsapp text-2xl"></i>
        </a>
    </div>

    <script>
        // Mobile menu toggle
        document.querySelector('nav button').addEventListener('click', function() {
            const menu = document.querySelector('nav .hidden.md\\:flex');
            menu.classList.toggle('hidden');
            menu.classList.toggle('flex');
            menu.classList.toggle('flex-col');
            menu.classList.toggle('absolute');
            menu.classList.toggle('top-16');
            menu.classList.toggle('left-0');
            menu.classList.toggle('right-0');
            menu.classList.toggle('bg-white');
            menu.classList.toggle('p-4');
            menu.classList.toggle('shadow-md');
        });

        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Form submission
        document.querySelector('.contact-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form values
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const phone = document.getElementById('phone').value;
            const message = document.getElementById('message').value;
            
            // Here you would typically send this data to your server
            console.log('Form submitted:', { name, email, phone, message });
            
            // Show success message
            alert('Thank you for your message! We will get back to you soon.');
            
            // Reset form
            this.reset();
        });
    </script>
</body>
</html>

```
