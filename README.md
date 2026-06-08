<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>D'Geral Pizza - Bella Vista Edition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght=300;400;500;600;700;800&family=Lobster&display=swap');
        
        body { 
            font-family: 'Poppins', sans-serif; 
            background-color: #1a1a1a;
        }
        .font-logo { 
            font-family: 'Lobster', cursive; 
        }
        
        /* CONTROL DE PASOS FIJOS */
        .page-step { 
            display: none; 
            height: 100%;
            flex-direction: column;
        }
        .page-step.active { 
            display: flex; 
        }

        /* ANIMACIÓN DE INGREDIENTES EN LA PIZZA */
        .ingredient-topping {
            position: absolute;
            font-size: 2rem;
            animation: popIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
            pointer-events: none;
            z-index: 20;
            filter: drop-shadow(2px 3px 2px rgba(0,0,0,0.35));
        }
        @keyframes popIn {
            0% { transform: scale(0) rotate(0deg); opacity: 0; }
            100% { transform: scale(1) rotate(var(--rot)); opacity: 1; }
        }
        
        .custom-scroll::-webkit-scrollbar {
            width: 4px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center p-0 sm:p-4 text-stone-800">

    <div class="w-full max-w-md bg-white shadow-2xl relative flex flex-col overflow-hidden" style="height: 840px; border-radius: 32px;">
        
        <!-- PÁGINA: INICIO -->
        <section id="page-inicio" class="page-step active bg-gradient-to-b from-[#ff9800] via-[#ef6c00] to-[#d84315] text-white">
            <div class="p-5 flex justify-between items-center shrink-0">
                <button class="bg-white/20 p-2.5 rounded-xl"><i data-lucide="menu" class="w-5 h-5"></i></button>
                <button class="bg-white/20 p-2.5 rounded-full"><i data-lucide="bell" class="w-5 h-5"></i></button>
            </div>

            <div class="flex-1 flex flex-col items-center justify-center text-center px-6 -mt-4 space-y-6">
                <div class="bg-[#e65100] px-6 py-2 rounded-full border border-orange-400/30 flex items-center gap-2 shadow-lg">
                    <span class="font-logo text-3xl tracking-wide text-white">D'Geral</span>
                    <i data-lucide="pizza" class="w-6 h-6 text-yellow-400 fill-yellow-400"></i>
                </div>

                <div class="space-y-2">
                    <h1 class="text-3xl font-extrabold tracking-tight leading-tight">¡Las mejores pizzas<br>hechas para ti!</h1>
                    <p class="text-orange-100/80 text-xs max-w-xs mx-auto">Disfruta de ingredientes frescos, combinaciones únicas y el mejor sabor.</p>
                </div>

                <div class="relative w-64 h-64 my-2 drop-shadow-2xl">
                    <div class="absolute inset-0 bg-black/10 rounded-full blur-xl transform translate-y-4"></div>
                    <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=500&q=80" alt="Pizza Principal" class="w-full h-full object-cover rounded-full border-4 border-orange-400/40">
                </div>
            </div>

            <div class="px-6 space-y-3 shrink-0">
                <button onclick="navigateTo('personalizar')" class="w-full bg-[#c62828] hover:bg-[#b71c1c] text-white font-bold py-4 px-6 rounded-2xl shadow-lg transition-all flex items-center justify-center gap-2 tracking-wide cursor-pointer text-sm">
                    <i data-lucide="pizza" class="w-4 h-4"></i> REALIZA TUS PEDIDOS &bull;
                </button>
                <button onclick="simularIngreso()" class="w-full bg-white hover:bg-orange-50 text-[#ef6c00] font-bold py-3 px-6 rounded-2xl shadow-md transition-all flex items-center justify-center gap-2 cursor-pointer text-sm">
                    <i data-lucide="user" class="w-4 h-4"></i> INGRESAR
                </button>
            </div>

            <div class="bg-[#b71c1c]/40 border-t border-white/10 p-4 mt-6 text-center">
                <div class="grid grid-cols-3 gap-1 text-[10px] text-orange-100 font-medium tracking-wider mb-2">
                    <div>SÍGUENOS :  D'Geral</div>
                    <div class="border-x border-white/20">CONTÁCTANOS</div>
                    <div>UBICACIÓN: c. Independencia</div>
                </div>
                <div class="grid grid-cols-3 gap-1 items-center justify-center text-white mb-2">
                    <div class="flex justify-center gap-2 text-sm">
                        <i data-lucide="facebook" class="w-4 h-4 cursor-pointer"></i>
                        <i data-lucide="instagram" class="w-4 h-4 cursor-pointer"></i>
                    </div>
                    <div class="text-xs font-bold flex justify-center items-center gap-1"><i data-lucide="phone" class="w-3 h-3"></i> 912-261-949</div>
                    <div class="flex justify-center"><i data-lucide="map-pin" class="w-4 h-4"></i></div>
                </div>
                <p class="text-[9px] text-orange-200/60">Proyecto desarrollado por <span class="font-bold text-white text-[10px]">CogniTec ❤️</span></p>
            </div>
        </section>

        <!-- PÁGINA: PERSONALIZAR -->
        <section id="page-personalizar" class="page-step bg-[#fdfbf7]">
            <div class="bg-[#ff9800] text-white p-4 flex justify-between items-center shadow-md shrink-0">
                <button onclick="navigateTo('inicio')" class="p-1 hover:bg-white/10 rounded-lg cursor-pointer"><i data-lucide="arrow-left" class="w-5 h-5"></i></button>
                <h2 class="text-sm font-bold tracking-widest uppercase">PERSONALIZA TU PIZZA</h2>
                <div class="relative bg-[#d84315] p-2 rounded-full cursor-pointer">
                    <i data-lucide="shopping-cart" class="w-4 h-4"></i>
                    <span class="absolute -top-1 -right-1 bg-white text-[#d84315] text-[9px] font-black rounded-full w-4 h-4 flex items-center justify-center border border-red-600">2</span>
                </div>
            </div>

            <div class="p-4 flex-1 overflow-y-auto space-y-4 custom-scroll">
                <div>
                    <h3 class="text-xs font-bold text-stone-700 uppercase tracking-wide mb-2">1. Elige el tamaño</h3>
                    <div class="grid grid-cols-3 gap-2">
                        <div id="size-pequena" onclick="selectSize('pequena', 15.00)" class="bg-white border border-stone-200 rounded-xl p-2.5 flex flex-col items-center justify-between text-center cursor-pointer transition-all">
                            <span class="text-[10px] font-bold text-stone-400 uppercase">Pequeña</span>
                            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=100&q=80" class="w-8 h-8 rounded-full object-cover my-1">
                            <span class="text-xs font-semibold text-stone-600">S/ 15.00</span>
                        </div>
                        <div id="size-mediana" onclick="selectSize('mediana', 25.00)" class="bg-white border-2 border-orange-500 ring-2 ring-orange-500/10 rounded-xl p-2.5 flex flex-col items-center justify-between text-center cursor-pointer transition-all">
                            <span class="text-[10px] font-bold text-orange-600 uppercase">Mediana</span>
                            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=100&q=80" class="w-10 h-10 rounded-full object-cover my-1">
                            <span class="text-xs font-bold text-orange-600">S/ 25.00</span>
                        </div>
                        <div id="size-grande" onclick="selectSize('grande', 35.00)" class="bg-white border border-stone-200 rounded-xl p-2.5 flex flex-col items-center justify-between text-center cursor-pointer transition-all">
                            <span class="text-[10px] font-bold text-stone-400 uppercase">Grande</span>
                            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=100&q=80" class="w-12 h-12 rounded-full object-cover my-1">
                            <span class="text-xs font-semibold text-stone-600">S/ 35.00</span>
                        </div>
                    </div>
                </div>

                <div>
                    <h3 class="text-xs font-bold text-stone-700 uppercase tracking-wide mb-1">2. Elige tus ingredientes</h3>
                    <div class="relative w-full h-56 flex items-center justify-center my-1">
                        <div id="pizza-canvas" class="relative w-44 h-44 rounded-full border-4 border-amber-800/10 bg-amber-100 shadow-md overflow-hidden flex items-center justify-center text-center p-4 z-10">
                            <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?auto=format&fit=crop&w=200&q=80" class="absolute w-full h-full object-cover opacity-90 z-0">
                            <p class="text-[9px] text-stone-900 font-bold z-10 pointer-events-none max-w-[100px] leading-tight bg-white/70 px-1.5 py-1 rounded shadow-xs">
                                <i data-lucide="hand" class="w-3.5 h-3.5 mx-auto mb-0.5 animate-bounce"></i> Elige ingredientes
                            </p>
                        </div>

                        <div class="absolute left-1 top-0 bottom-0 flex flex-col justify-between py-1 z-20">
                            <button onclick="toggleIngredient('tomate')" id="btn-tomate" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🍅</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">TOMATE</span></button>
                            <button onclick="toggleIngredient('jamon')" id="btn-jamon" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🍖</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">JAMÓN</span></button>
                            <button onclick="toggleIngredient('aceitunas')" id="btn-aceitunas" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🫒</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">ACEITUNAS</span></button>
                        </div>
                        <div class="absolute bottom-0 left-16 right-16 flex justify-between z-20">
                            <button onclick="toggleIngredient('pimiento')" id="btn-pimiento" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🫑</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">PIMIENTO</span></button>
                            <button onclick="toggleIngredient('pepperoni')" id="btn-pepperoni" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🍕</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">PEPPERONI</span></button>
                        </div>
                        <div class="absolute right-1 top-0 bottom-0 flex flex-col justify-between py-1 z-20">
                            <button onclick="toggleIngredient('queso')" id="btn-queso" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🧀</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">QUESO</span></button>
                            <button onclick="toggleIngredient('champinon')" id="btn-champinon" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🍄</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">CHAMPIÑÓN</span></button>
                            <button onclick="toggleIngredient('cebolla')" id="btn-cebolla" class="bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer"><span class="text-base leading-none">🧅</span><span class="text-[8px] font-bold mt-0.5 text-stone-500">CEBOLLA</span></button>
                        </div>
                    </div>
                </div>

                <div>
                    <div class="bg-white border border-stone-200 rounded-xl p-3 flex justify-between items-center shadow-xs">
                        <div>
                            <span class="text-[10px] font-bold text-stone-400 block mb-1">3. CANTIDAD</span>
                            <div class="flex items-center bg-stone-100 rounded-lg p-0.5 border border-stone-200">
                                <button onclick="updateQuantity(-1)" class="w-7 h-7 font-bold text-stone-600 hover:bg-white rounded shadow-2xs cursor-pointer">-</button>
                                <span id="pizza-qty" class="w-7 text-center text-xs font-bold">1</span>
                                <button onclick="updateQuantity(1)" class="w-7 h-7 font-bold text-stone-600 hover:bg-white rounded shadow-2xs cursor-pointer">+</button>
                            </div>
                        </div>
                        <div class="text-right">
                            <span class="text-[9px] font-bold text-stone-400 block tracking-wider">PRECIO TOTAL</span>
                            <span class="text-lg font-black text-orange-600">S/ <span id="pizza-price">25.00</span></span>
                        </div>
                    </div>
                </div>

                <div class="space-y-1">
                    <div class="flex justify-between text-[10px] font-bold text-stone-500">
                        <span>PROGRESO DE TU PIZZA</span>
                        <span id="progress-percent">40%</span>
                    </div>
                    <div class="w-full bg-stone-200 h-1.5 rounded-full overflow-hidden">
                        <div id="progress-bar" class="bg-green-500 h-full transition-all duration-300" style="width: 40%"></div>
                    </div>
                </div>
            </div>

            <div class="p-4 bg-white border-t border-stone-100 shrink-0">
                <button onclick="navigateTo('pago')" class="w-full bg-[#c62828] hover:bg-[#b71c1c] text-white font-bold py-3.5 px-6 rounded-xl flex justify-between items-center transition-all cursor-pointer shadow-md text-xs tracking-wider">
                    <span>CONTINUAR</span>
                    <i data-lucide="chevron-right" class="w-4 h-4 bg-white text-[#c62828] rounded-full p-0.5"></i>
                </button>
            </div>
        </section>

        <!-- PÁGINA: PAGO -->
        <section id="page-pago" class="page-step bg-[#fdfbf7]">
            <div class="bg-[#ff9800] text-white p-4 flex justify-between items-center shadow-md shrink-0">
                <button onclick="navigateTo('personalizar')" class="p-1 hover:bg-white/10 rounded-lg cursor-pointer"><i data-lucide="arrow-left" class="w-5 h-5"></i></button>
                <h2 class="text-sm font-bold tracking-widest uppercase">PAGO Y CONFIRMACIÓN</h2>
                <div class="w-5"></div>
            </div>

            <div class="p-4 flex-1 overflow-y-auto space-y-4 custom-scroll">
                <h3 class="text-xs font-bold text-stone-500 text-center uppercase tracking-wider">RESUMEN DE TU PEDIDO</h3>

                <div class="bg-white border border-stone-100 rounded-2xl p-3 flex gap-3 shadow-xs items-center">
                    <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=150&q=80" alt="Pizza Mini" class="w-16 h-16 rounded-xl object-cover border border-amber-100">
                    <div class="flex-1 min-w-0 text-xs">
                        <h4 id="summary-size-title" class="font-bold text-orange-600 text-sm">Pizza Mediana</h4>
                        <p class="text-[10px] text-stone-400 font-semibold mt-0.5">Ingredientes:</p>
                        <p id="summary-ingredients" class="text-[10px] text-stone-600 italic truncate">Ninguno seleccionado</p>
                        <div class="flex justify-between items-center mt-1 pt-1 border-t border-stone-50 text-[10px]">
                            <span class="text-stone-500">Cantidad: <strong id="summary-qty">1</strong></span>
                            <span class="font-bold text-stone-700">Total: <span class="text-orange-600 font-black text-xs">S/ <span id="summary-total">25.00</span></span></span>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-3 items-start">
                    <div class="space-y-2">
                        <h4 class="text-[10px] font-bold text-stone-700 uppercase tracking-wide">MÉTODO DE PAGO</h4>
                        
                        <label onclick="selectPaymentMethod('yape')" class="flex items-center gap-2 bg-white border border-stone-200 p-2 rounded-xl cursor-pointer text-xs shadow-2xs">
                            <input type="radio" name="pay-group" id="radio-yape" checked class="accent-purple-600">
                            <span class="bg-purple-600 text-white font-extrabold text-[8px] px-1.5 py-0.5 rounded uppercase">Yape</span>
                            <span class="text-[10px] font-medium text-stone-700">Yape</span>
                        </label>

                        <label onclick="selectPaymentMethod('plin')" class="flex items-center gap-2 bg-white border border-stone-200 p-2 rounded-xl cursor-pointer text-xs shadow-2xs">
                            <input type="radio" name="pay-group" id="radio-plin" class="accent-cyan-500">
                            <span class="bg-cyan-500 text-white font-extrabold text-[8px] px-1.5 py-0.5 rounded uppercase">Plin</span>
                            <span class="text-[10px] font-medium text-stone-700">Plin</span>
                        </label>

                        <label onclick="selectPaymentMethod('tarjeta')" class="flex items-center gap-2 bg-white border border-stone-200 p-2 rounded-xl cursor-pointer text-xs shadow-2xs">
                            <input type="radio" name="pay-group" id="radio-tarjeta" class="accent-blue-600">
                            <i data-lucide="credit-card" class="w-3.5 h-3.5 text-blue-600"></i>
                            <span class="text-[10px] font-medium text-stone-700">Tarjeta</span>
                        </label>

                        <label onclick="selectPaymentMethod('efectivo')" class="flex items-center gap-2 bg-white border border-stone-200 p-2 rounded-xl cursor-pointer text-xs shadow-2xs">
                            <input type="radio" name="pay-group" id="radio-efectivo" class="accent-green-600">
                            <i data-lucide="banknote" class="w-3.5 h-3.5 text-green-600"></i>
                            <span class="text-[10px] font-medium text-stone-700">Efectivo</span>
                        </label>
                    </div>

                    <div class="space-y-2">
                        <h4 class="text-[10px] font-bold text-stone-700 uppercase tracking-wide">DIRECCIÓN DE ENTREGA</h4>
                        <div class="space-y-1.5 relative">
                            <div class="relative">
                                <i data-lucide="map-pin" class="w-3.5 h-3.5 text-stone-400 absolute left-2.5 top-2.5"></i>
                                <input type="text" id="input-direccion" placeholder="Ingresa tu dirección" class="w-full text-[10px] pl-7 pr-2 py-2 rounded-xl border border-stone-200 bg-white focus:outline-none focus:border-orange-400 shadow-2xs">
                            </div>
                            <input type="text" id="input-referencia" placeholder="Referencia (opcional)" class="w-full text-[10px] px-2.5 py-2 rounded-xl border border-stone-200 bg-white focus:outline-none focus:border-orange-400 shadow-2xs">
                            <input type="text" id="input-detalle" placeholder="Número / Departamento" class="w-full text-[10px] px-2.5 py-2 rounded-xl border border-stone-200 bg-white focus:outline-none focus:border-orange-400 shadow-2xs">
                        </div>
                    </div>
                </div>

                <div class="bg-green-50 border border-green-200 rounded-xl p-2 text-[10px] text-green-800 font-medium flex items-center justify-center gap-1.5">
                    <i data-lucide="lock" class="w-3.5 h-3.5"></i> Tu pago está 100% seguro
                </div>
            </div>

            <div class="bg-white p-4 border-t border-stone-100 shrink-0 space-y-3">
                <button id="btn-confirmar" onclick="processFinalOrder()" class="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-3.5 px-6 rounded-xl flex items-center justify-center gap-2 shadow-md text-xs tracking-wide cursor-pointer disabled:opacity-50">
                    <span id="text-confirmar">CONFIRMAR PEDIDO</span><i data-lucide="check-circle" class="w-4 h-4"></i>
                </button>

                <div class="bg-gradient-to-r from-[#ef6c00] to-[#d84315] text-white p-2.5 rounded-2xl shadow-sm flex items-center gap-3">
                    <div class="bg-white/20 p-2 rounded-xl text-yellow-300">
                        <i data-lucide="bike" class="w-6 h-6"></i>
                    </div>
                    <div>
                        <p class="font-logo text-sm leading-tight">¡Gracias por elegir D'Geral!</p>
                        <p class="text-[8px] text-orange-200">Proyecto desarrollado por Cognitech ❤️</p>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <script>
        lucide.createIcons();

        // =========================================================
        // URL DE ENLACE CON GOOGLE SHEETS
        // =========================================================
        const WEB_APP_URL = "https://script.google.com/macros/s/AKfycbx5ry-uYIgnET8g3e-6qTsZAmYXnFDbmoaCLu5yIfPab6SXfVL2bF3iPN4bZAc1fS9v/exec"; 

        let currentQty = 1;
        let selectedIngredients = [];
        let basePizzaPrice = 25.00; 
        let currentSizeName = 'Mediana';
        let activePaymentMethod = 'yape';

        const ingredientToppingMap = {
            tomate: '🍅', queso: '🧀', champinon: '🍄', pepperoni: '🍕',
            pimiento: '🫑', cebolla: '🧅', aceitunas: '🫒', jamon: '🍖'
        };

        function navigateTo(pageId) {
            document.querySelectorAll('.page-step').forEach(p => p.classList.remove('active'));
            const targetPage = document.getElementById('page-' + pageId);
            if (targetPage) {
                targetPage.classList.add('active');
            }
            if (pageId === 'pago') {
                updateSummaryDOM();
            }
        }

        function simularIngreso() {
            alert("¡Ingreso Exitoso!\nBienvenido al sistema D'Geral.");
            navigateTo('personalizar');
        }

        function selectSize(sizeId, price) {
            basePizzaPrice = price;
            currentSizeName = sizeId.charAt(0).toUpperCase() + sizeId.slice(1);
            
            ['pequena', 'mediana', 'grande'].forEach(s => {
                const element = document.getElementById('size-' + s);
                if (element) {
                    element.className = "bg-white border border-stone-200 rounded-xl p-2.5 flex flex-col items-center justify-between text-center cursor-pointer transition-all";
                    element.querySelector('span').className = "text-[10px] font-bold text-stone-400 uppercase";
                }
            });

            const activeElement = document.getElementById('size-' + sizeId);
            if (activeElement) {
                activeElement.className = "bg-white border-2 border-orange-500 ring-2 ring-orange-500/10 rounded-xl p-2.5 flex flex-col items-center justify-between text-center cursor-pointer transition-all";
                activeElement.querySelector('span').className = "text-[10px] font-bold text-orange-600 uppercase";
            }

            updateTotal();
        }

        function toggleIngredient(id) {
            const btn = document.getElementById('btn-' + id);
            if (selectedIngredients.includes(id)) {
                selectedIngredients = selectedIngredients.filter(i => i !== id);
                btn.className = "bg-white border border-stone-200 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer";
            } else {
                selectedIngredients.push(id);
                btn.className = "bg-orange-50 border-orange-500 ring-2 ring-orange-400/20 rounded-xl p-1.5 w-14 h-12 flex flex-col items-center justify-center shadow-xs cursor-pointer";
            }
            updateTotal();
            renderIngredientsOnPizza();
            updateProgressBar();
        }

        function renderIngredientsOnPizza() {
            const canvas = document.getElementById('pizza-canvas');
            document.querySelectorAll('.ingredient-topping').forEach(el => el.remove());

            const positions = [
                {top: '25%', left: '25%'}, {top: '25%', left: '70%'},
                {top: '70%', left: '30%'}, {top: '65%', left: '65%'},
                {top: '45%', left: '48%'}, {top: '48%', left: '22%'},
                {top: '20%', left: '48%'}, {top: '50%', left: '75%'}
            ];

            selectedIngredients.forEach((ingId, ingIndex) => {
                const emoji = ingredientToppingMap[ingId];
                for(let k = 0; k < 3; k++) {
                    const idx = (ingIndex * 3 + k) % positions.length;
                    const basePos = positions[idx];
                    const offsetTop = (Math.sin(k * 45) * 12);
                    const offsetLeft = (Math.cos(k * 45) * 12);

                    const span = document.createElement('span');
                    span.className = 'ingredient-topping';
                    span.innerText = emoji;
                    span.style.top = `calc(${basePos.top} + ${offsetTop}px)`;
                    span.style.left = `calc(${basePos.left} + ${offsetLeft}px)`;
                    span.style.setProperty('--rot', `${((ingIndex * 60 + k * 115) % 360) + (Math.random() * 20 - 10)}deg`);
                    canvas.appendChild(span);
                }
            });
        }

        function updateQuantity(amt) {
            currentQty = Math.max(1, currentQty + amt);
            document.getElementById('pizza-qty').textContent = currentQty;
            updateTotal();
        }

        function updateTotal() {
            let total = (basePizzaPrice + (selectedIngredients.length * 2.50)) * currentQty;
            document.getElementById('pizza-price').textContent = total.toFixed(2);
        }

        function updateProgressBar() {
            let percent = Math.min(100, 40 + (selectedIngredients.length * 10));
            document.getElementById('progress-percent').textContent = percent + '%';
            document.getElementById('progress-bar').style.width = percent + '%';
        }

        function selectPaymentMethod(methodId) {
            activePaymentMethod = methodId;
            document.getElementById('radio-' + methodId).checked = true;
        }

        function updateSummaryDOM() {
            let finalPrice = document.getElementById('pizza-price').textContent;
            
            document.getElementById('summary-size-title').textContent = "Pizza " + currentSizeName;
            document.getElementById('summary-qty').textContent = currentQty;
            document.getElementById('summary-total').textContent = finalPrice;
            
            if (selectedIngredients.length > 0) {
                const nombres = selectedIngredients.map(i => i.charAt(0).toUpperCase() + i.slice(1));
                document.getElementById('summary-ingredients').textContent = nombres.join(', ');
            } else {
                document.getElementById('summary-ingredients').textContent = "Solo masa y queso base";
            }
        }

        // =========================================================
        // ENVÍO DE DATOS REAL A GOOGLE SHEETS
        // =========================================================
        function processFinalOrder() {
            const dirInput = document.getElementById('input-direccion').value.trim();
            const refInput = document.getElementById('input-referencia').value.trim();
            const detInput = document.getElementById('input-detalle').value.trim();

            if (!dirInput) {
                alert("Por favor, ingresa tu dirección de entrega.");
                return;
            }

            const direccionCompleta = `${dirInput} (Ref: ${refInput || 'Ninguna'}) - Depto/Nro: ${detInput || 'N/A'}`;
            const totalFinal = document.getElementById('pizza-price').textContent;
            const listaIngredientes = selectedIngredients.length > 0 ? selectedIngredients.join(', ') : 'Ninguno';

            const btnConfirmar = document.getElementById('btn-confirmar');
            const txtConfirmar = document.getElementById('text-confirmar');

            btnConfirmar.disabled = true;
            txtConfirmar.textContent = "ENVIANDO PEDIDO...";

            const urlEnvio = `${WEB_APP_URL}?tamano=${encodeURIComponent(currentSizeName)}&ingredientes=${encodeURIComponent(listaIngredientes)}&cantidad=${currentQty}&total=${totalFinal}&metodoPago=${encodeURIComponent(activePaymentMethod.toUpperCase())}&direccion=${encodeURIComponent(direccionCompleta)}`;

            fetch(urlEnvio, { method: 'POST', mode: 'no-cors' })
            .then(() => {
                alert(`¡Pedido Confirmado con Éxito!\n\nLos detalles han sido registrados en la base de datos de Google Sheets.\nMétodo: ${activePaymentMethod.toUpperCase()}\nSu Pizza D'Geral va en camino.`);
                
                document.getElementById('input-direccion').value = "";
                document.getElementById('input-referencia').value = "";
                document.getElementById('input-detalle').value = "";
                navigateTo('inicio');
            })
            .catch(error => {
                console.error("Error:", error);
                alert("Hubo un percance al conectar con la base de datos, pero el pedido fue procesado internamente.");
            })
            .finally(() => {
                btnConfirmar.disabled = false;
                txtConfirmar.textContent = "CONFIRMAR PEDIDO";
            });
        }
    </script>
</body>
</html>
