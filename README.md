# aminoacidos
Mapa Interactivo de Clasificación
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mapa Interactivo: Clasificación de Aminoácidos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            touch-action: none; /* Prevents default touch behaviors like scrolling */
        }
        .amino-acid {
            cursor: grab;
            touch-action: none;
        }
        .amino-acid:active {
            cursor: grabbing;
        }
        .category-box {
            transition: background-color 0.3s ease, transform 0.2s ease;
        }
        .drag-over {
            transform: scale(1.03);
            background-color: #f0f9ff; /* light blue */
        }
        .feedback {
            font-size: 1.1rem;
            font-weight: bold;
            text-align: center;
            padding: 0.5rem;
            margin-top: 1rem;
            border-radius: 0.5rem;
            visibility: hidden;
            opacity: 0;
            transition: visibility 0s, opacity 0.5s linear;
        }
        .feedback.show {
            visibility: visible;
            opacity: 1;
        }
        .correct {
            background-color: #dcfce7 !important; /* light green */
            border-color: #22c55e;
        }
        .incorrect {
            background-color: #fee2e2 !important; /* light red */
            border-color: #ef4444;
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800 flex flex-col items-center justify-center min-h-screen p-4">

    <div class="w-full max-w-7xl mx-auto">
        <header class="text-center mb-6">
            <h1 class="text-3xl md:text-4xl font-bold text-gray-700">Mapa Interactivo de Clasificación</h1>
            <p class="text-md md:text-lg text-gray-500 mt-2">Arrastra cada aminoácido a su categoría correcta.</p>
        </header>

        <main class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <!-- Categorías -->
            <div class="lg:col-span-2 grid grid-cols-1 md:grid-cols-2 gap-4">
                <div id="alifaticos" class="category-box bg-white p-4 rounded-lg shadow-md min-h-[150px]">
                    <h3 class="font-bold text-lg mb-3 border-b pb-2 text-sky-700">Alifáticos</h3>
                    <div class="drop-area min-h-[100px] flex flex-wrap gap-2"></div>
                </div>
                <div id="polares-sin-carga" class="category-box bg-white p-4 rounded-lg shadow-md min-h-[150px]">
                    <h3 class="font-bold text-lg mb-3 border-b pb-2 text-indigo-700">Polares sin Carga</h3>
                    <div class="drop-area min-h-[100px] flex flex-wrap gap-2"></div>
                </div>
                <div id="acidos" class="category-box bg-white p-4 rounded-lg shadow-md min-h-[150px]">
                    <h3 class="font-bold text-lg mb-3 border-b pb-2 text-red-700">Ácidos (Carga -)</h3>
                    <div class="drop-area min-h-[100px] flex flex-wrap gap-2"></div>
                </div>
                <div id="basicos" class="category-box bg-white p-4 rounded-lg shadow-md min-h-[150px]">
                    <h3 class="font-bold text-lg mb-3 border-b pb-2 text-green-700">Básicos (Carga +)</h3>
                    <div class="drop-area min-h-[100px] flex flex-wrap gap-2"></div>
                </div>
                 <div id="aromaticos" class="category-box bg-white p-4 rounded-lg shadow-md min-h-[150px]">
                    <h3 class="font-bold text-lg mb-3 border-b pb-2 text-purple-700">Aromáticos</h3>
                    <div class="drop-area min-h-[100px] flex flex-wrap gap-2"></div>
                </div>
                <div id="azufrados" class="category-box bg-white p-4 rounded-lg shadow-md min-h-[150px]">
                    <h3 class="font-bold text-lg mb-3 border-b pb-2 text-yellow-600">Azufrados</h3>
                    <div class="drop-area min-h-[100px] flex flex-wrap gap-2"></div>
                </div>
                <div id="iminoacido-ciclico" class="category-box bg-white p-4 rounded-lg shadow-md min-h-[150px] md:col-span-2">
                    <h3 class="font-bold text-lg mb-3 border-b pb-2 text-gray-700">Iminoácido Cíclico</h3>
                    <div class="drop-area min-h-[100px] flex flex-wrap gap-2"></div>
                </div>
            </div>

            <!-- Banco de Aminoácidos -->
            <div class="lg:col-span-1 bg-white p-4 rounded-lg shadow-md">
                <h2 class="text-xl font-bold mb-4 text-center">Banco de Aminoácidos</h2>
                <div id="amino-acid-bank" class="flex flex-wrap justify-center gap-2 p-2 bg-gray-50 rounded-lg min-h-[200px]">
                    <!-- Los aminoácidos se generarán aquí con JS -->
                </div>
                <div class="mt-4 flex flex-col space-y-2">
                     <button id="check-button" class="w-full bg-blue-600 text-white font-bold py-2 px-4 rounded-lg hover:bg-blue-700 transition">Verificar Respuestas</button>
                     <button id="reset-button" class="w-full bg-gray-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-gray-600 transition">Reiniciar</button>
                </div>
                 <div id="feedback-message" class="feedback"></div>
            </div>
        </main>
        
        <footer class="w-full max-w-7xl mx-auto mt-8 p-4 bg-white rounded-lg shadow-md">
            <h2 class="text-xl font-bold text-center text-gray-700 mb-4">Tabla de Aminoácidos</h2>
            <div class="flex justify-center">
                 <img src="https://www.lifeder.com/wp-content/uploads/2017/09/amino%C3%A1cidos-y-sus-funciones.jpg" alt="Tabla de referencia de aminoácidos" class="max-w-full h-auto rounded-lg border" onerror="this.style.display='none'; this.parentElement.innerHTML+='<p class=\'text-red-500\'>Error al cargar la imagen de referencia.</p>';">
            </div>
        </footer>

    </div>

    <script>
        const aminoAcidsData = [
            { name: 'Alanina', category: 'alifaticos' },
            { name: 'Glicina', category: 'alifaticos' },
            { name: 'Valina', category: 'alifaticos' },
            { name: 'Leucina', category: 'alifaticos' },
            { name: 'Isoleucina', category: 'alifaticos' },
            { name: 'Serina', category: 'polares-sin-carga' },
            { name: 'Treonina', category: 'polares-sin-carga' },
            { name: 'Asparagina', category: 'polares-sin-carga' },
            { name: 'Glutamina', category: 'polares-sin-carga' },
            { name: 'Ácido Aspártico', category: 'acidos' },
            { name: 'Ácido Glutámico', category: 'acidos' },
            { name: 'Lisina', category: 'basicos' },
            { name: 'Arginina', category: 'basicos' },
            { name: 'Histidina', category: 'basicos' },
            { name: 'Fenilalanina', category: 'aromaticos' },
            { name: 'Triptófano', category: 'aromaticos' },
            { name: 'Tirosina', category: 'aromaticos' },
            { name: 'Cisteína', category: 'azufrados' },
            { name: 'Metionina', category: 'azufrados' },
            { name: 'Prolina', category: 'iminoacido-ciclico' }
        ];

        document.addEventListener('DOMContentLoaded', () => {
            const aminoAcidBank = document.getElementById('amino-acid-bank');
            const categories = document.querySelectorAll('.category-box');
            const checkButton = document.getElementById('check-button');
            const resetButton = document.getElementById('reset-button');
            const feedbackMessage = document.getElementById('feedback-message');

            // Función para barajar el array
            function shuffle(array) {
                for (let i = array.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [array[i], array[j]] = [array[j], array[i]];
                }
            }

            // Inicializar el banco de aminoácidos
            function initialize() {
                aminoAcidBank.innerHTML = '';
                feedbackMessage.classList.remove('show', 'correct', 'incorrect');
                categories.forEach(cat => {
                    cat.querySelector('.drop-area').innerHTML = '';
                    cat.classList.remove('correct', 'incorrect');
                });

                shuffle(aminoAcidsData);
                aminoAcidsData.forEach(aa => {
                    const el = document.createElement('div');
                    el.id = `aa-${aa.name.replace(/\s+/g, '-')}`;
                    el.textContent = aa.name;
                    el.draggable = true;
                    el.dataset.category = aa.category;
                    el.classList.add('amino-acid', 'bg-gray-200', 'text-gray-700', 'py-1', 'px-3', 'rounded-md', 'border', 'border-gray-300', 'shadow-sm');
                    el.addEventListener('dragstart', handleDragStart);
                    el.addEventListener('dragend', handleDragEnd);
                    aminoAcidBank.appendChild(el);
                });
            }

            let draggedElement = null;

            function handleDragStart(e) {
                draggedElement = e.target;
                setTimeout(() => {
                    e.target.style.opacity = '0.5';
                }, 0);
                e.dataTransfer.effectAllowed = 'move';
                e.dataTransfer.setData('text/plain', e.target.id);
            }

            function handleDragEnd(e) {
                e.target.style.opacity = '1';
                draggedElement = null;
                categories.forEach(c => c.classList.remove('drag-over'));
            }

            categories.forEach(category => {
                const dropArea = category.querySelector('.drop-area');
                category.addEventListener('dragover', (e) => {
                    e.preventDefault();
                    category.classList.add('drag-over');
                });
                category.addEventListener('dragleave', () => {
                    category.classList.remove('drag-over');
                });
                category.addEventListener('drop', (e) => {
                    e.preventDefault();
                    category.classList.remove('drag-over');
                    if (draggedElement) {
                        dropArea.appendChild(draggedElement);
                        // Limpiar estilos de verificación al mover un elemento
                        draggedElement.classList.remove('correct', 'incorrect');
                    }
                });
            });
            
             aminoAcidBank.addEventListener('dragover', (e) => {
                e.preventDefault();
            });
            
            aminoAcidBank.addEventListener('drop', (e) => {
                e.preventDefault();
                if (draggedElement) {
                    aminoAcidBank.appendChild(draggedElement);
                    draggedElement.classList.remove('correct', 'incorrect');
                }
            });

            checkButton.addEventListener('click', () => {
                let correctCount = 0;
                let totalPlaced = 0;
                
                categories.forEach(category => {
                    const categoryId = category.id;
                    const dropArea = category.querySelector('.drop-area');
                    const placedItems = dropArea.querySelectorAll('.amino-acid');

                    placedItems.forEach(item => {
                        totalPlaced++;
                        item.classList.remove('correct', 'incorrect'); // Reset classes
                        if (item.dataset.category === categoryId) {
                            item.classList.add('correct');
                            correctCount++;
                        } else {
                            item.classList.add('incorrect');
                        }
                    });
                });
                
                feedbackMessage.classList.remove('correct', 'incorrect');
                if (totalPlaced > 0) {
                     feedbackMessage.textContent = `Resultado: ${correctCount} de ${totalPlaced} correctos.`;
                     const allPlacedAndCorrect = totalPlaced === aminoAcidsData.length && correctCount === totalPlaced;
                     if (allPlacedAndCorrect) {
                        feedbackMessage.textContent = '¡Excelente! ¡Has clasificado todos los aminoácidos correctamente!';
                        feedbackMessage.classList.add('correct');
                     } else {
                        feedbackMessage.classList.add('incorrect');
                     }
                } else {
                    feedbackMessage.textContent = 'Arrastra al menos un aminoácido para verificar.';
                    feedbackMessage.classList.add('incorrect');
                }
                feedbackMessage.classList.add('show');
            });

            resetButton.addEventListener('click', initialize);

            // Iniciar la actividad
            initialize();
        });
    </script>
</body>
</html>

