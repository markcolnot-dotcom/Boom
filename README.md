<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tableau de Bord des Commandes Wave</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body { font-family: 'Inter', sans-serif; background-color: #f7f9fb; }
        .status-pill { padding: 4px 8px; border-radius: 9999px; font-size: 0.75rem; font-weight: 600; }
        .status-attendu { background-color: #fef3c7; color: #b45309; }
        .status-recu { background-color: #d1fae5; color: #065f46; }
    </style>
</head>
<body class="p-4 sm:p-8">

    <div class="max-w-7xl mx-auto">
        <header class="mb-8">
            <h1 class="text-3xl font-extrabold text-blue-600">Tableau de Bord des Commandes</h1>
            <p class="mt-2 text-gray-500">Suivi en temps réel des commandes via le formulaire TikTok. **Mettez à jour le statut après confirmation de paiement Wave.**</p>
            <p id="auth-status" class="text-xs text-red-500 mt-2"></p>
        </header>

        <div class="overflow-x-auto bg-white rounded-xl shadow-2xl">
            <table class="min-w-full divide-y divide-gray-200">
                <thead class="bg-gray-50">
                    <tr>
                        <th class="px-6 py-3 text-left text-xs font-bold text-gray-500 uppercase tracking-wider">Date</th>
                        <th class="px-6 py-3 text-left text-xs font-bold text-gray-500 uppercase tracking-wider">Client & Contact</th>
                        <th class="px-6 py-3 text-left text-xs font-bold text-gray-500 uppercase tracking-wider">Articles Commandés</th>
                        <th class="px-6 py-3 text-left text-xs font-bold text-gray-500 uppercase tracking-wider">Total</th>
                        <th class="px-6 py-3 text-left text-xs font-bold text-gray-500 uppercase tracking-wider">Statut</th>
                        <th class="px-6 py-3 text-left text-xs font-bold text-gray-500 uppercase tracking-wider">Action</th>
                    </tr>
                </thead>
                <tbody id="orders-body" class="bg-white divide-y divide-gray-200">
                    <!-- Les commandes seront insérées ici -->
                </tbody>
            </table>
            <p id="loading-message" class="text-center p-8 text-gray-500">Chargement des commandes...</p>
        </div>
    </div>

    <!-- Firebase SDK Imports & Logic -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, onSnapshot, query, doc, updateDoc, serverTimestamp, setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // IMPORTANT: Variables globales
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        // Éléments DOM
        const ordersBody = document.getElementById('orders-body');
        const loadingMessage = document.getElementById('loading-message');
        const authStatus = document.getElementById('auth-status');

        // Variables Firebase
        let db;
        let auth;
        let userId = null;
        let isAuthReady = false;

        // Activer les logs de debug pour Firestore
        setLogLevel('Debug');

        // --- 0. Initialisation et Authentification Firebase ---
        try {
            const app = initializeApp(firebaseConfig);
            db = getFirestore(app);
            auth = getAuth(app);
            authStatus.textContent = "Authentification en cours...";

            onAuthStateChanged(auth, async (user) => {
                if (user) {
                    userId = user.uid;
                    isAuthReady = true;
                    authStatus.textContent = '';
                    console.log("Utilisateur administrateur authentifié (UID):", userId);
                    loadOrders();
                } else {
                    try {
                        if (initialAuthToken) {
                            await signInWithCustomToken(auth, initialAuthToken);
                        } else {
                            await signInAnonymously(auth);
                        }
                    } catch (error) {
                        console.error("Erreur d'authentification Firebase:", error);
                        authStatus.textContent = `Erreur de connexion. Veuillez rafraîchir.`;
                        isAuthReady = true;
                    }
                }
            });

        } catch (error) {
            console.error("Erreur lors de l'initialisation de Firebase:", error);
            authStatus.textContent = `Erreur critique: La base de données n'a pu être initialisée.`;
        }
        
        // --- Fonctions Utilitaires ---

        function formatCurrency(amount) {
            return new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'XOF' }).format(amount);
        }

        function formatDate(timestamp) {
            if (timestamp && timestamp.seconds) {
                return new Date(timestamp.seconds * 1000).toLocaleString('fr-FR');
            }
            return 'N/A';
        }

        function getStatusClasses(status) {
            if (status === 'Wave - Paiement Reçu') {
                return 'status-recu';
            }
            return 'status-attendu';
        }

        function getStatusText(status) {
            if (status === 'Wave - Paiement Reçu') {
                return 'PAYÉ / CONFIRMÉ';
            }
            return 'PAIEMENT ATTENDU';
        }
        
        // --- 1. Affichage des Commandes ---
        
        function renderOrder(doc) {
            const data = doc.data();
            const orderId = doc.id;

            const tr = document.createElement('tr');
            tr.className = 'hover:bg-gray-50';
            tr.innerHTML = `
                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${formatDate(data.timestamp)}</td>
                <td class="px-6 py-4 text-sm text-gray-900">
                    <div class="font-bold">${data.customerName}</div>
                    <div class="text-blue-600 font-mono text-xs">${data.customerPhone}</div>
                    <div class="text-xs text-gray-500 mt-1">Livraison: ${data.deliveryAddress}</div>
                </td>
                <td class="px-6 py-4 text-sm text-gray-700">
                    <ul class="list-disc list-inside space-y-1">
                        ${data.items.map(item => `
                            <li>
                                ${item.quantity}x ${item.name} 
                                ${item.size ? `(<span class="font-semibold">${item.size}</span>)` : ''} 
                                <span class="text-xs text-gray-400">(${formatCurrency(item.unitPrice)} unité)</span>
                            </li>
                        `).join('')}
                    </ul>
                </td>
                <td class="px-6 py-4 whitespace-nowrap text-lg font-bold text-red-600">
                    ${formatCurrency(data.totalAmount)}
                </td>
                <td class="px-6 py-4 whitespace-nowrap">
                    <span id="status-${orderId}" class="status-pill ${getStatusClasses(data.status)}">
                        ${getStatusText(data.status)}
                    </span>
                </td>
                <td class="px-6 py-4 whitespace-nowrap text-right text-sm font-medium">
                    <button id="confirm-btn-${orderId}" 
                        data-order-id="${orderId}"
                        class="px-3 py-1 rounded-lg text-white font-semibold transition duration-150 ease-in-out disabled:opacity-50
                        ${data.status === 'Wave - Paiement Reçu' ? 'bg-gray-400 cursor-not-allowed' : 'bg-green-600 hover:bg-green-700'}"
                        ${data.status === 'Wave - Paiement Reçu' ? 'disabled' : ''}>
                        Confirmer Paiement
                    </button>
                </td>
            `;

            ordersBody.prepend(tr); // Afficher les nouvelles commandes en haut
            
            // Attacher l'écouteur d'événement au bouton
            const confirmButton = tr.querySelector(`#confirm-btn-${orderId}`);
            if (confirmButton && data.status !== 'Wave - Paiement Reçu') {
                confirmButton.addEventListener('click', () => updateOrderStatus(orderId, confirmButton));
            }
        }
        
        // --- 2. Mise à Jour en Temps Réel et Opérations ---
        
        function loadOrders() {
            if (!isAuthReady || !db) return;

            const ordersCollectionPath = `artifacts/${appId}/public/data/orders`;
            const q = query(collection(db, ordersCollectionPath));
            
            // Écoute des changements en temps réel
            onSnapshot(q, (snapshot) => {
                loadingMessage.classList.add('hidden');
                
                // Gérer les mises à jour et suppressions de documents
                snapshot.docChanges().forEach((change) => {
                    const orderId = change.doc.id;
                    const existingRow = document.querySelector(`#confirm-btn-${orderId}`)?.closest('tr');

                    if (change.type === "added") {
                        if (!existingRow) {
                            renderOrder(change.doc);
                        }
                    } else if (change.type === "modified") {
                        // Supprimer l'ancienne ligne et ré-ajouter la nouvelle pour une mise à jour propre
                        if (existingRow) existingRow.remove();
                        renderOrder(change.doc);
                    } else if (change.type === "removed") {
                        if (existingRow) existingRow.remove();
                    }
                });

                if (ordersBody.children.length === 0) {
                    loadingMessage.textContent = "Aucune commande trouvée pour le moment.";
                    loadingMessage.classList.remove('hidden');
                }
            }, (error) => {
                console.error("Erreur lors de la récupération des commandes:", error);
                loadingMessage.textContent = "Erreur de connexion à la base de données. Veuillez vérifier la console.";
            });
        }

        async function updateOrderStatus(orderId, buttonElement) {
            if (!db) {
                console.error("Base de données non initialisée.");
                return;
            }

            // Désactiver le bouton pendant le processus
            buttonElement.disabled = true;
            buttonElement.textContent = 'Mise à jour...';
            buttonElement.classList.remove('bg-green-600', 'hover:bg-green-700');
            buttonElement.classList.add('bg-gray-500');

            try {
                const orderRef = doc(db, `artifacts/${appId}/public/data/orders`, orderId);
                
                await updateDoc(orderRef, {
                    status: 'Wave - Paiement Reçu', // Nouveau statut final
                    confirmationTimestamp: serverTimestamp(),
                    confirmedBy: userId 
                });

                // Le onSnapshot ci-dessus gérera la mise à jour visuelle.
                console.log(`Statut de la commande ${orderId} mis à jour.`);

            } catch (error) {
                console.error("Erreur lors de la mise à jour du statut:", error);
                // En cas d'échec, restaurer l'état du bouton
                buttonElement.disabled = false;
                buttonElement.textContent = 'Confirmer Paiement';
                buttonElement.classList.remove('bg-gray-500');
                buttonElement.classList.add('bg-green-600', 'hover:bg-green-700');
            }
        }
    </script>
</body>
</html>

