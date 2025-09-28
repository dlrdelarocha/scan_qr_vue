<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lector de Códigos QR con Vue.js</title>
    <!-- Tailwind CSS for modern and responsive design -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Vue.js library -->
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <!-- Library to scan QR codes from the browser -->
    <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
    
    <style>
        /* Custom styles for the scanner border animation */
        #reader {
            position: relative;
            border: 4px solid transparent;
        }
        .scan-line {
            position: absolute;
            left: 0;
            top: 0;
            right: 0;
            height: 3px;
            background: #4ade80;
            box-shadow: 0 0 10px #4ade80;
            animation: scan 2s linear infinite;
        }
        @keyframes scan {
            0% { top: 0; }
            100% { top: 100%; }
        }
        /* Vue transitions for a better experience */
        .fade-enter-active, .fade-leave-active {
            transition: opacity 0.5s ease;
        }
        .fade-enter-from, .fade-leave-to {
            opacity: 0;
        }
    </style>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen font-sans">
    
    <div id="app" class="container mx-auto p-4 max-w-lg w-full">
        <div class="bg-white rounded-2xl shadow-xl p-6 md:p-8 text-center">
            
            <h1 class="text-3xl font-bold text-gray-800 mb-2">Lector de QR (Vue.js)</h1>
            <p class="text-gray-500 mb-6">{{ statusText }}</p>

            <!-- Container for the camera view -->
            <div v-show="isScanning" class="w-full aspect-square bg-gray-200 rounded-xl overflow-hidden mx-auto mb-6">
                 <div id="reader" class="w-full h-full"></div>
            </div>

            <!-- Button to start the scanner -->
            <button v-if="!isScanning && !scanResult" @click="startScanning" class="w-full bg-blue-500 hover:bg-blue-600 text-white font-bold py-3 px-4 rounded-lg transition duration-300 ease-in-out transform hover:scale-105">
                Iniciar Escáner
            </button>
            
            <!-- Container to show the result -->
            <transition name="fade">
                <div v-if="scanResult" class="mt-6">
                    <h2 class="text-xl font-bold text-gray-700 mb-2">Contenido del QR:</h2>
                    <div class="bg-gray-100 p-4 rounded-lg break-words text-left">
                        <p class="text-gray-800">{{ scanResult }}</p>
                    </div>
                    <!-- Button to open link if it's a URL -->
                    <a v-if="isUrl" :href="scanResult" target="_blank" class="mt-4 w-full bg-green-500 hover:bg-green-600 text-white font-bold py-3 px-4 rounded-lg transition duration-300 ease-in-out transform hover:scale-105 inline-block">
                        Abrir Enlace
                    </a>
                    <!-- Button to scan again -->
                    <button @click="scanAgain" class="mt-4 w-full bg-gray-500 hover:bg-gray-600 text-white font-bold py-3 px-4 rounded-lg transition duration-300">
                        Escanear de Nuevo
                    </button>
                </div>
            </transition>
        </div>
        <footer class="text-center text-gray-400 mt-4 text-sm">
            Creado con Vue.js y html5-qrcode
        </footer>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getFirestore, collection, addDoc, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- REAL Firebase Configuration ---
        // ¡IMPORTANT! REPLACE THIS with your own Firebase project configuration
        const firebaseConfig = {
            apiKey: "TU_API_KEY",
            authDomain: "TU_PROJECT_ID.firebaseapp.com",
            projectId: "TU_PROJECT_ID",
            storageBucket: "TU_PROJECT_ID.appspot.com",
            messagingSenderId: "TU_SENDER_ID",
            appId: "TU_APP_ID"
        };
        
        // Initialize Firebase
        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);
        console.log("Firebase connected.");
        
        const { createApp } = Vue;

        createApp({
            data() {
                return {
                    html5QrCode: null,
                    isScanning: false,
                    scanResult: null,
                    statusText: 'Presiona el botón para iniciar el escáner.'
                }
            },
            computed: {
                isUrl() {
                    if (!this.scanResult) return false;
                    try {
                        const url = new URL(this.scanResult);
                        return url.protocol === "http:" || url.protocol === "https:";
                    } catch (_) {
                        return false;  
                    }
                }
            },
            methods: {
                startScanning() {
                    this.isScanning = true;
                    this.scanResult = null;
                    this.statusText = 'Apunta la cámara al código QR...';
                    
                    this.html5QrCode = new Html5Qrcode("reader");
                    const config = { fps: 10, qrbox: { width: 250, height: 250 } };

                    this.html5QrCode.start(
                        { facingMode: "environment" },
                        config,
                        this.onScanSuccess,
                        this.onScanFailure
                    ).catch(err => {
                        console.error("Error starting the scanner:", err);
                        this.statusText = 'Error: Could not access the camera.';
                        this.isScanning = false;
                    });
                },
                stopScanning() {
                    if (this.html5QrCode && this.isScanning) {
                        this.html5QrCode.stop()
                            .then(() => {
                                this.isScanning = false;
                                console.log("Scanner stopped.");
                            })
                            .catch(err => console.error("Error stopping the scanner:", err));
                    }
                },
                onScanSuccess(decodedText, decodedResult) {
                    this.scanResult = decodedText;
                    this.stopScanning();
                    this.saveScanToFirebase(decodedText);
                },
                onScanFailure(error) {
                    // Can be ignored for continuous scanning
                },
                scanAgain() {
                    this.scanResult = null;
                    this.startScanning();
                },
                async saveScanToFirebase(data) {
                    this.statusText = 'Guardando en la base de datos...';
                    
                    const scanRecord = {
                        content: data,
                        timestamp: serverTimestamp(), // Use server time for consistency
                    };

                    try {
                        const docRef = await addDoc(collection(db, "scans"), scanRecord);
                        console.log("Document saved with ID: ", docRef.id);
                        this.statusText = "¡Código QR escaneado y guardado!";
                    } catch (e) {
                        console.error("Error adding document: ", e);
                        this.statusText = "Error al guardar en la base de datos.";
                    }
                }
            },
            beforeUnmount() {
                // Make sure to stop the camera if the component is destroyed
                this.stopScanning();
            }
        }).mount('#app');
    </script>
</body>
</html>

