<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Control de Renovaciones - PANAXTREAMING</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- SheetJS (xlsx) para exportar directamente a Excel real (.xlsx) -->
    <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
        .drop-active {
            border-color: #6366f1 !important;
            background-color: #eef2ff !important;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 min-h-screen flex flex-col">

    <!-- Barra Superior -->
    <header class="bg-gradient-to-r from-slate-900 via-indigo-950 to-slate-900 text-white shadow-lg sticky top-0 z-30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5">
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
                <!-- Logo y Título -->
                <div class="flex items-center gap-3">
                    <div class="bg-amber-500/20 border border-amber-400/40 p-2.5 rounded-xl">
                        <i data-lucide="tv" class="w-6 h-6 text-amber-400"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2 flex-wrap">
                            <h1 class="text-lg sm:text-xl font-extrabold tracking-tight">PANAXTREAMING</h1>
                            <span class="text-[11px] font-semibold uppercase tracking-wider bg-indigo-500/30 text-indigo-200 px-2.5 py-0.5 rounded-full border border-indigo-400/30">
                                Control de Renovaciones
                            </span>
                            <span class="inline-flex items-center gap-1 text-[11px] font-semibold bg-emerald-500/20 text-emerald-300 px-2.5 py-0.5 rounded-full border border-emerald-400/30">
                                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                                En Línea (Equipo)
                            </span>
                        </div>
                        <p class="text-xs text-slate-300 mt-0.5">Extracción por captura IA, cálculo BCV, WhatsApp automático y exportación Excel para Drive</p>
                    </div>
                </div>

                <!-- Botones Principales de Acción -->
                <div class="flex flex-wrap items-center gap-2">
                    <!-- Campo Tasa BCV del día -->
                    <div class="flex items-center gap-2 bg-amber-500/15 border border-amber-400/40 px-3 py-1.5 rounded-xl shadow-sm">
                        <div class="flex items-center gap-1 text-amber-300 text-xs font-bold whitespace-nowrap">
                            <i data-lucide="banknote" class="w-4 h-4"></i>
                            <span>Tasa BCV:</span>
                        </div>
                        <input
                            type="number"
                            id="bcvRateInput"
                            step="0.01"
                            min="0"
                            placeholder="Ej: 48.50"
                            oninput="handleBcvRateChange(this.value)"
                            class="w-24 bg-slate-900/90 text-amber-200 font-bold text-xs sm:text-sm px-2.5 py-1 rounded-lg border border-amber-400/40 focus:outline-none focus:ring-2 focus:ring-amber-400 text-right"
                        >
                        <span class="text-[11px] font-semibold text-amber-300/90">Bs/$</span>
                    </div>

                    <!-- Botón Subir Captura de Pantalla (IA) -->
                    <label for="screenshotInput" class="cursor-pointer inline-flex items-center gap-2 bg-indigo-600 hover:bg-indigo-500 active:scale-95 text-white text-xs sm:text-sm font-semibold px-3.5 py-2.5 rounded-xl shadow-md transition">
                        <i data-lucide="image-plus" class="w-4 h-4"></i>
                        <span>Subir Captura (IA)</span>
                        <input id="screenshotInput" type="file" accept="image/*" multiple class="hidden">
                    </label>

                    <!-- Botón Agregar Cliente Manual -->
                    <button onclick="openAddModal()" class="inline-flex items-center gap-1.5 bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-600 text-xs sm:text-sm font-medium px-3 py-2.5 rounded-xl transition">
                        <i data-lucide="user-plus" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Nuevo</span>
                    </button>

                    <!-- Botón Exportar Excel -->
                    <button onclick="exportToExcel()" class="inline-flex items-center gap-1.5 bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold px-3.5 py-2.5 rounded-xl shadow-md transition">
                        <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                        <span>Exportar Excel</span>
                    </button>

                    <!-- Botón Abrir Google Drive -->
                    <a href="https://drive.google.com/drive/my-drive" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 bg-sky-600 hover:bg-sky-500 text-white text-xs sm:text-sm font-semibold px-3 py-2.5 rounded-xl shadow-md transition" title="Abrir tu Google Drive para subir el Excel exportado">
                        <i data-lucide="hard-drive" class="w-4 h-4"></i>
                        <span class="hidden md:inline">Abrir Drive</span>
                    </a>

                    <!-- Menú Respaldo / Sincronización -->
                    <button onclick="openBackupModal()" class="bg-white/10 hover:bg-white/20 text-white p-2.5 rounded-xl border border-white/20 transition" title="Estado de Sincronización y Respaldo">
                        <i data-lucide="cloud" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Contenido Principal -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5 space-y-5">

        <!-- Zona de Arrastrar / Pegar Capturas + Estadísticas -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
            <!-- Dropzone de Capturas -->
            <div id="dropZone" class="lg:col-span-5 bg-white border-2 border-dashed border-slate-300 rounded-2xl p-4 flex flex-col justify-center items-center text-center transition cursor-pointer hover:border-indigo-400" onclick="document.getElementById('screenshotInput').click()">
                <div class="flex items-center gap-3">
                    <div class="bg-indigo-50 text-indigo-600 p-2.5 rounded-xl">
                        <i data-lucide="scan-text" class="w-6 h-6"></i>
                    </div>
                    <div class="text-left">
                        <p class="text-sm font-bold text-slate-800">Extraer clientes desde captura de pantalla</p>
                        <p class="text-xs text-slate-500">Haz clic para subir, arrastra imágenes aquí o pega con <kbd class="px-1.5 py-0.5 bg-slate-100 border rounded text-[10px] font-mono">Ctrl+V</kbd></p>
                    </div>
                </div>
                <!-- Barra de progreso de IA -->
                <div id="aiLoader" class="hidden w-full mt-3 pt-3 border-t border-slate-100">
                    <div class="flex items-center justify-center gap-2 text-xs font-semibold text-indigo-600">
                        <svg class="animate-spin h-4 w-4 text-indigo-600" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"></path>
                        </svg>
                        <span id="aiLoaderText">Analizando captura con Gemini IA...</span>
                    </div>
                </div>
            </div>

            <!-- Tarjetas de Resumen en Tiempo Real -->
            <div class="lg:col-span-7 grid grid-cols-2 sm:grid-cols-4 gap-3">
                <div class="bg-white rounded-2xl p-3.5 border border-slate-200/80 shadow-sm flex flex-col justify-between">
                    <span class="text-xs font-semibold text-slate-500 uppercase">Total Clientes</span>
                    <div class="flex items-end justify-between mt-2">
                        <span id="statTotal" class="text-2xl font-extrabold text-slate-900">0</span>
                        <span class="bg-slate-100 text-slate-600 p-1.5 rounded-lg"><i data-lucide="users" class="w-4 h-4"></i></span>
                    </div>
                </div>
                <div class="bg-emerald-50/70 rounded-2xl p-3.5 border border-emerald-200 shadow-sm flex flex-col justify-between">
                    <span class="text-xs font-semibold text-emerald-700 uppercase">Renovadas</span>
                    <div class="flex items-end justify-between mt-2">
                        <span id="statRenovada" class="text-2xl font-extrabold text-emerald-700">0</span>
                        <span class="bg-emerald-100 text-emerald-700 p-1.5 rounded-lg"><i data-lucide="check-circle-2" class="w-4 h-4"></i></span>
                    </div>
                </div>
                <div class="bg-rose-50/70 rounded-2xl p-3.5 border border-rose-200 shadow-sm flex flex-col justify-between">
                    <span class="text-xs font-semibold text-rose-700 uppercase">No Renovó</span>
                    <div class="flex items-end justify-between mt-2">
                        <span id="statNoRenovo" class="text-2xl font-extrabold text-rose-700">0</span>
                        <span class="bg-rose-100 text-rose-700 p-1.5 rounded-lg"><i data-lucide="x-circle" class="w-4 h-4"></i></span>
                    </div>
                </div>
                <div class="bg-amber-50/70 rounded-2xl p-3.5 border border-amber-200 shadow-sm flex flex-col justify-between">
                    <span class="text-xs font-semibold text-amber-700 uppercase">Pendientes</span>
                    <div class="flex items-end justify-between mt-2">
                        <span id="statPendiente" class="text-2xl font-extrabold text-amber-700">0</span>
                        <span class="bg-amber-100 text-amber-700 p-1.5 rounded-lg"><i data-lucide="clock" class="w-4 h-4"></i></span>
                    </div>
                </div>
            </div>
        </div>

        <!-- Barra de Filtros y Controles -->
        <div class="bg-white rounded-2xl p-3.5 border border-slate-200/80 shadow-sm flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3">
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5 flex-1">
                <!-- Buscador -->
                <div class="relative flex-1 max-w-md">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
                    <input id="searchInput" type="text" oninput="renderTable()" placeholder="Buscar cliente, teléfono o usuario..." class="w-full pl-9 pr-3 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-indigo-500">
                </div>

                <!-- Filtro Plataforma -->
                <select id="filterPlatform" onchange="renderTable()" class="text-sm bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    <option value="ALL">Todas las Plataformas</option>
                    <option value="Panaxtreaming">Panaxtreaming</option>
                    <option value="StellaTV">StellaTV</option>
                    <option value="Flujo TV">Flujo TV</option>
                    <option value="Netflix">Netflix</option>
                    <option value="Amazon Prime">Amazon Prime</option>
                </select>

                <!-- Filtro Estado -->
                <select id="filterStatus" onchange="renderTable()" class="text-sm bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    <option value="ALL">Todos los Estados</option>
                    <option value="Pendiente">Pendientes</option>
                    <option value="Renovada">Renovada (Verde)</option>
                    <option value="No renovó">No renovó (Rojo)</option>
                </select>
            </div>

            <!-- Opciones de envío y limpieza -->
            <div class="flex flex-wrap items-center justify-between md:justify-end gap-2 pt-2 md:pt-0 border-t md:border-t-0 border-slate-100">
                <label class="inline-flex items-center gap-2 text-xs font-medium text-slate-600 cursor-pointer select-none bg-slate-50 px-3 py-2 rounded-xl border border-slate-200">
                    <input id="openWaToggle" type="checkbox" checked class="rounded text-indigo-600 focus:ring-indigo-500">
                    <span>Abrir WhatsApp al copiar</span>
                </label>

                <button onclick="resetFilters()" class="text-xs font-medium text-slate-500 hover:text-slate-800 px-2.5 py-2 rounded-xl hover:bg-slate-100 transition">
                    Limpiar filtros
                </button>
            </div>
        </div>

        <!-- Tabla Principal de Clientes -->
        <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                    <thead>
                        <tr class="bg-slate-900 text-white text-[11px] uppercase tracking-wider">
                            <th class="py-3.5 px-3 font-bold text-center w-10">#</th>
                            <th class="py-3.5 px-3 font-bold">Cliente</th>
                            <th class="py-3.5 px-3 font-bold">Plataforma</th>
                            <th class="py-3.5 px-3 font-bold">Tipo</th>
                            <th class="py-3.5 px-3 font-bold">Costo Hoy (BCV)</th>
                            <th class="py-3.5 px-3 font-bold w-36">Usuario</th>
                            <th class="py-3.5 px-3 font-bold">Vence</th>
                            <th class="py-3.5 px-3 font-bold text-center">Días</th>
                            <th class="py-3.5 px-3 font-bold">Teléfono</th>
                            <th class="py-3.5 px-3 font-bold text-center">Acción WhatsApp</th>
                            <th class="py-3.5 px-3 font-bold">Fecha y Hora Contacto</th>
                            <th class="py-3.5 px-3 font-bold w-40">Estado Renovación</th>
                            <th class="py-3.5 px-3 font-bold text-center w-20">Ver</th>
                        </tr>
                    </thead>
                    <tbody id="clientsTableBody" class="divide-y divide-slate-200/80 text-sm">
                        <!-- Filas generadas dinámicamente por JavaScript -->
                    </tbody>
                </table>
            </div>

            <!-- Estado vacío si no hay resultados -->
            <div id="emptyState" class="hidden py-12 px-4 text-center">
                <div class="bg-slate-100 w-12 h-12 rounded-2xl flex items-center justify-center mx-auto mb-3 text-slate-400">
                    <i data-lucide="inbox" class="w-6 h-6"></i>
                </div>
                <p class="text-sm font-semibold text-slate-700">No hay clientes que coincidan con tu búsqueda</p>
                <p class="text-xs text-slate-500 mt-1">Prueba limpiar los filtros o sube una nueva captura de pantalla.</p>
            </div>
        </div>
    </main>

    <!-- Footer con Acciones de Jornada -->
    <footer class="bg-white border-t border-slate-200 py-4 mt-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-500">
            <div class="flex items-center gap-2">
                <span id="syncDot" class="w-2.5 h-2.5 rounded-full bg-amber-400 animate-pulse"></span>
                <span id="syncStatusText" class="font-medium text-slate-700">Conectando a la base de datos compartida del equipo...</span>
            </div>
            <div class="flex items-center gap-4">
                <button onclick="clearForNewDay()" class="text-amber-700 hover:text-amber-800 font-medium flex items-center gap-1">
                    <i data-lucide="calendar-plus" class="w-3.5 h-3.5"></i>
                    Nueva Jornada (Vaciar lista)
                </button>
                <button onclick="restoreInitial38()" class="text-indigo-600 hover:text-indigo-800 font-medium flex items-center gap-1">
                    <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                    Restaurar 38 iniciales
                </button>
            </div>
        </div>
    </footer>

    <!-- Notificación Flotante (Toast) -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Modal: Vista Previa del Mensaje Generado -->
    <div id="previewModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="bg-slate-900 text-white px-5 py-4 flex items-center justify-between">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i data-lucide="message-square" class="w-5 h-5 text-emerald-400"></i>
                    Vista Previa del Mensaje de WhatsApp
                </h3>
                <button onclick="closeModal('previewModal')" class="text-slate-400 hover:text-white">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-5 space-y-4">
                <pre id="previewMessageContent" class="bg-emerald-50/60 border border-emerald-200 rounded-xl p-4 text-xs sm:text-sm text-slate-800 whitespace-pre-wrap font-sans leading-relaxed"></pre>
                <div class="flex justify-end gap-2">
                    <button onclick="closeModal('previewModal')" class="px-4 py-2 text-sm font-medium text-slate-600 hover:bg-slate-100 rounded-xl">Cerrar</button>
                    <button id="previewCopyBtn" class="px-4 py-2 text-sm font-semibold bg-emerald-600 hover:bg-emerald-500 text-white rounded-xl flex items-center gap-1.5">
                        <i data-lucide="copy" class="w-4 h-4"></i>
                        Copiar y Registrar Hora
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal: Agregar Cliente Manual -->
    <div id="addModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="bg-slate-900 text-white px-5 py-4 flex items-center justify-between">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i data-lucide="user-plus" class="w-5 h-5 text-indigo-400"></i>
                    Agregar Cliente Manualmente
                </h3>
                <button onclick="closeModal('addModal')" class="text-slate-400 hover:text-white">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleAddClient(event)" class="p-5 space-y-3 text-sm">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nombre del Cliente *</label>
                    <input id="newCliente" type="text" required placeholder="Ej. Richard Bracho" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Plataforma</label>
                        <select id="newPlataforma" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                            <option value="Panaxtreaming">Panaxtreaming</option>
                            <option value="StellaTV">StellaTV</option>
                            <option value="Flujo TV">Flujo TV</option>
                            <option value="Netflix">Netflix</option>
                            <option value="Amazon Prime">Amazon Prime</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Tipo</label>
                        <select id="newTipo" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                            <option value="Pantalla">Pantalla</option>
                            <option value="Pantalla (2x)">Pantalla (2x)</option>
                            <option value="Cuenta completa">Cuenta completa</option>
                            <option value="Cuenta completa (4x)">Cuenta completa (4x)</option>
                            <option value="Cuenta VIP">Cuenta VIP</option>
                        </select>
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Usuario</label>
                        <input id="newUsuario" type="text" placeholder="Ej. egueleza" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Teléfono *</label>
                        <input id="newTelefono" type="text" required placeholder="Ej. 04144616611" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Fecha Vence</label>
                        <input id="newVence" type="text" value="04/12/2026" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">Días</label>
                        <input id="newDias" type="text" value="Hoy" class="w-full px-3 py-2 border border-slate-300 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                    </div>
                </div>
                <div class="pt-3 flex justify-end gap-2">
                    <button type="button" onclick="closeModal('addModal')" class="px-4 py-2 text-slate-600 hover:bg-slate-100 rounded-xl font-medium">Cancelar</button>
                    <button type="submit" class="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white rounded-xl font-semibold">Guardar Cliente</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal: Respaldo JSON y Guía Google Drive -->
    <div id="backupModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="bg-indigo-950 text-white px-5 py-4 flex items-center justify-between">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i data-lucide="cloud" class="w-5 h-5 text-amber-400"></i>
                    Sincronización en Línea y Google Drive
                </h3>
                <button onclick="closeModal('backupModal')" class="text-indigo-200 hover:text-white">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-5 space-y-4 text-sm text-slate-600">
                <div class="bg-indigo-50 border border-indigo-200 rounded-xl p-3.5 text-indigo-950">
                    <p class="font-bold flex items-center gap-1.5 mb-1">
                        <i data-lucide="wifi" class="w-4 h-4 text-emerald-600"></i>
                        Sincronización en Línea Activa para Todo el Equipo
                    </p>
                    <p class="text-xs leading-relaxed">
                        1. Todos los cambios (clientes nuevos, capturas extraídas con IA, usuarios, Tasa BCV, horas de contacto y estados) se guardan automáticamente en la nube en tiempo real.<br>
                        2. Cualquier miembro de tu equipo que abra este enlace verá la tabla actualizada al instante sin tener que enviarse archivos.<br>
                        3. Si además deseas guardar un archivo en tu carpeta de Google Drive, haz clic en <strong>Exportar Excel</strong> y súbelo directamente a tu Drive.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <button onclick="downloadJsonBackup()" class="flex items-center justify-center gap-2 bg-slate-800 hover:bg-slate-700 text-white font-semibold py-2.5 px-4 rounded-xl transition">
                        <i data-lucide="download" class="w-4 h-4"></i>
                        Descargar Respaldo JSON
                    </button>
                    <label class="flex items-center justify-center gap-2 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 font-semibold py-2.5 px-4 rounded-xl cursor-pointer transition">
                        <i data-lucide="upload" class="w-4 h-4"></i>
                        Cargar Respaldo JSON
                        <input type="file" accept=".json" onchange="restoreJsonBackup(event)" class="hidden">
                    </label>
                </div>
            </div>
        </div>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, updateDoc, deleteDoc, onSnapshot, collection, getDocs, writeBatch } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // =========================================================================
        // 1. BASE DE DATOS INICIAL (38 REGISTROS EXACTOS EXTRAÍDOS DE LAS CAPTURAS)
        // =========================================================================
        const INITIAL_CLIENTS = [
            { id: "1", orderIndex: 1, cliente: "Richard Bracho", plataforma: "StellaTV", tipo: "Pantalla", usuario: "egueleza", vence: "04/12/2026", dias: "Hoy", telefono: "04144616611", recordatorios: "Correo 03/12 | WA 04/12", fechaContacto: "", estado: "Pendiente" },
            { id: "2", orderIndex: 2, cliente: "Gerson Mujica", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04244340721", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "3", orderIndex: 3, cliente: "Gerson Mujica", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04244340721", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "4", orderIndex: 4, cliente: "Marley Guevara", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04241860080", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "5", orderIndex: 5, cliente: "Pablo Torres", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04147222614", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "6", orderIndex: 6, cliente: "Eddy Guerra", plataforma: "StellaTV", tipo: "Cuenta completa (4x)", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04126968176", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "7", orderIndex: 7, cliente: "Tilson Batista", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04120315367", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "8", orderIndex: 8, cliente: "Pedro Castro", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04247358941", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "9", orderIndex: 9, cliente: "EDGAR MORILLO", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04120677629", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "10", orderIndex: 10, cliente: "Javier Antequera", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04125734931", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "11", orderIndex: 11, cliente: "JESSIKA Márquez", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04247317099", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "12", orderIndex: 12, cliente: "leoner Alberto Gutiérrez Navarro", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04246576710", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "13", orderIndex: 13, cliente: "Rafael Fonseca", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04128556416", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "14", orderIndex: 14, cliente: "Raul García", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04120351690", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "15", orderIndex: 15, cliente: "José Chipia", plataforma: "Netflix", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04126968176", recordatorios: "WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "16", orderIndex: 16, cliente: "Mariosky Ordaz", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04249153818", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "17", orderIndex: 17, cliente: "Deivis Marin", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04121143515", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "18", orderIndex: 18, cliente: "Claudio levexier", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "424-6396501", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "19", orderIndex: 19, cliente: "Luis hernandez", plataforma: "Panaxtreaming", tipo: "Cuenta completa", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04129842514", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "20", orderIndex: 20, cliente: "Santos Osmey Correa Zambrano", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "0424730195", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "21", orderIndex: 21, cliente: "Carlos Quiñones", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04243188180", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "22", orderIndex: 22, cliente: "Yuleima Sojo", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "424-2429514", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "23", orderIndex: 23, cliente: "Neyeska Varela", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04162996103", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "24", orderIndex: 24, cliente: "Richard Martínez", plataforma: "StellaTV", tipo: "Cuenta completa (4x)", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04127357053", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "25", orderIndex: 25, cliente: ". Daniel Coronado", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "0414-7711041", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "26", orderIndex: 26, cliente: "Sindy Belisario", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "0424-9027804", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "27", orderIndex: 27, cliente: "María Monsalve", plataforma: "Amazon Prime", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04242578986", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "28", orderIndex: 28, cliente: "Johaglis Ramirez", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04168572503", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "29", orderIndex: 29, cliente: "FREDERIX BRICEÑO", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04126618482", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "30", orderIndex: 30, cliente: "Maybee Sánchez", plataforma: "Panaxtreaming", tipo: "Pantalla (2x)", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04147155225", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "31", orderIndex: 31, cliente: "Guberto García", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04143687596", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "32", orderIndex: 32, cliente: "Luis Monrroy", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04144820723", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "33", orderIndex: 33, cliente: "Manuel Ramirez", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04147158322", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "34", orderIndex: 34, cliente: "Manrique Navas", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "0412 8438648", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "35", orderIndex: 35, cliente: "David Montero", plataforma: "StellaTV", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04243380228", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "36", orderIndex: 36, cliente: "Edgar Rojas", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "412-1672951", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "37", orderIndex: 37, cliente: "Edwin Benitez", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "04/12/2026", dias: "Hoy", telefono: "04128765993", recordatorios: "Correo 03/12 | WA 03/12", fechaContacto: "", estado: "Pendiente" },
            { id: "38", orderIndex: 38, cliente: "German Zambrano", plataforma: "Panaxtreaming", tipo: "Pantalla", usuario: "", vence: "05/12/2026", dias: "1 d", telefono: "04127716940", recordatorios: "Sin recordatorios", fechaContacto: "", estado: "Pendiente" }
        ];

        let clients = [];
        let bcvRate = 0;
        let db = null;
        let auth = null;
        let currentUser = null;
        let bcvSaveTimer = null;

        const appId = typeof __app_id !== "undefined" ? __app_id : "default-app-id";
        const firebaseConfig = typeof __firebase_config !== "undefined" ? JSON.parse(__firebase_config) : null;

        // =========================================================================
        // 2. INICIALIZACIÓN Y SINCRONIZACIÓN EN TIEMPO REAL PARA TODO EL EQUIPO
        // =========================================================================
        window.onload = async function () {
            setupDragAndPaste();
            lucide.createIcons();

            if (firebaseConfig) {
                try {
                    const app = initializeApp(firebaseConfig);
                    db = getFirestore(app);
                    auth = getAuth(app);

                    if (typeof __initial_auth_token !== "undefined" && __initial_auth_token) {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }
                    currentUser = auth.currentUser;

                    if (currentUser) {
                        await initRealtimeTeamSync();
                    }
                } catch (err) {
                    console.error("Error conectando al servidor compartido:", err);
                    updateSyncIndicator(false, "Modo local (revisa tu conexión a internet)");
                    clients = JSON.parse(JSON.stringify(INITIAL_CLIENTS));
                    updatePlatformFilterOptions();
                    renderTable();
                }
            } else {
                updateSyncIndicator(false, "Modo local activo");
                clients = JSON.parse(JSON.stringify(INITIAL_CLIENTS));
                updatePlatformFilterOptions();
                renderTable();
            }
        };

        function updateSyncIndicator(online, text) {
            const dot = document.getElementById("syncDot");
            const label = document.getElementById("syncStatusText");
            if (!dot || !label) return;
            dot.className = online
                ? "w-2.5 h-2.5 rounded-full bg-emerald-500"
                : "w-2.5 h-2.5 rounded-full bg-rose-500";
            label.textContent = text;
        }

        function getClientsCollectionRef() {
            return collection(db, "artifacts", appId, "public", "data", "renovaciones_clientes");
        }

        function getSettingsDocRef() {
            return doc(db, "artifacts", appId, "public", "data", "renovaciones_config", "general");
        }

        async function initRealtimeTeamSync() {
            if (!currentUser || !db) return;

            const initialSnap = await getDocs(getClientsCollectionRef());
            if (initialSnap.empty) {
                const batch = writeBatch(db);
                INITIAL_CLIENTS.forEach(item => {
                    const ref = doc(getClientsCollectionRef(), String(item.id));
                    batch.set(ref, item);
                });
                await batch.commit();
            }

            onSnapshot(
                getClientsCollectionRef(),
                (snapshot) => {
                    const loaded = [];
                    snapshot.forEach(docSnap => {
                        loaded.push({ id: docSnap.id, ...docSnap.data() });
                    });
                    loaded.sort((a, b) => (Number(a.orderIndex) || 0) - (Number(b.orderIndex) || 0));
                    clients = loaded;
                    updatePlatformFilterOptions();
                    renderTable();
                    updateSyncIndicator(true, "En línea • Sincronizado en tiempo real para todo el equipo");
                },
                (error) => {
                    console.error("Error en sincronización de clientes:", error);
                    updateSyncIndicator(false, "Error de sincronización en tiempo real");
                }
            );

            onSnapshot(
                getSettingsDocRef(),
                (docSnap) => {
                    if (docSnap.exists()) {
                        const data = docSnap.data();
                        const serverRate = parseFloat(data.bcvRate) || 0;
                        if (serverRate !== bcvRate) {
                            bcvRate = serverRate;
                            const input = document.getElementById("bcvRateInput");
                            if (input && document.activeElement !== input) {
                                input.value = bcvRate > 0 ? bcvRate : "";
                            }
                            renderTable();
                        }
                    }
                },
                (error) => {
                    console.error("Error leyendo configuración compartida:", error);
                }
            );
        }

        function handleBcvRateChange(val) {
            const parsed = parseFloat(val);
            bcvRate = !isNaN(parsed) && parsed > 0 ? parsed : 0;
            renderTable();

            clearTimeout(bcvSaveTimer);
            bcvSaveTimer = setTimeout(async () => {
                if (!currentUser || !db) return;
                try {
                    await setDoc(getSettingsDocRef(), {
                        bcvRate: bcvRate,
                        updatedAt: new Date().toISOString()
                    }, { merge: true });
                } catch (e) {
                    console.error("Error guardando Tasa BCV en línea:", e);
                }
            }, 400);
        }

        // =========================================================================
        // 3. CÁLCULO DE PRECIOS Y GENERACIÓN DE MENSAJE WHATSAPP PERSONALIZADO
        // =========================================================================
        function formatBsAmount(amount) {
            return amount.toLocaleString("es-VE", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        }

        function calculateRenewalPricing(item) {
            const plat = (item.plataforma || "").toLowerCase().trim();
            const tipo = (item.tipo || "").toLowerCase().trim();
            const isComplete = tipo.includes("completa") || tipo.includes("4x") || tipo.includes("vip");
            const isTwoScreens = !isComplete && (tipo.includes("2x") || tipo.includes("2"));

            let usdPrice = null;
            let fixedBsText = null;
            let extraNote = "";
            let badgeText = "";
            let subBadgeText = "";

            if (plat.includes("stella")) {
                if (isComplete) {
                    usdPrice = 14;
                    extraNote = " 🎁 ¡Recuerda que al renovar cuenta completa recibes un OBSEQUIO: 1 pantalla Amazon Prime!";
                } else if (isTwoScreens) {
                    usdPrice = 8.4;
                } else {
                    usdPrice = 4.8;
                }
            } else if (plat.includes("panax")) {
                if (isComplete) {
                    usdPrice = 9;
                } else if (isTwoScreens) {
                    usdPrice = 7;
                } else {
                    usdPrice = 4;
                }
            } else if (plat.includes("flujo")) {
                if (isComplete) {
                    usdPrice = 11;
                } else {
                    usdPrice = 4.5;
                }
            } else if (plat.includes("netflix")) {
                if (isComplete) {
                    fixedBsText = "8.500 Bs.";
                    badgeText = "8.500 Bs.";
                    subBadgeText = "Monto fijo VIP";
                } else {
                    fixedBsText = "7.500 Bs.";
                    badgeText = "7.500 Bs.";
                    subBadgeText = "Monto fijo Pantalla";
                }
            } else {
                badgeText = "Consultar tarifa";
                subBadgeText = item.plataforma || "Personalizado";
                return {
                    badgeText,
                    subBadgeText,
                    messageDetail: `consultar tarifa vigente para ${item.plataforma} (${item.tipo}).`
                };
            }

            if (fixedBsText) {
                return {
                    badgeText,
                    subBadgeText,
                    messageDetail: `${fixedBsText}`
                };
            }

            const usdLabel = `${usdPrice}$`;
            if (bcvRate > 0) {
                const totalBs = usdPrice * bcvRate;
                const formattedBs = formatBsAmount(totalBs);
                return {
                    badgeText: `Bs. ${formattedBs}`,
                    subBadgeText: `${usdLabel} × ${bcvRate}`,
                    messageDetail: `${usdLabel} (Bs. ${formattedBs}) a tasa BCV.${extraNote}`
                };
            } else {
                return {
                    badgeText: usdLabel,
                    subBadgeText: "Falta Tasa BCV",
                    messageDetail: `${usdLabel} (Ingresa la Tasa BCV arriba para ver el total en Bs.).${extraNote}`
                };
            }
        }

        function buildWhatsAppMessage(item) {
            const platUpper = (item.plataforma || "STELLATV").toUpperCase();
            const tipoFormateado = item.tipo === "Pantalla" ? "1 Pantalla" : (item.tipo || "1 Pantalla");
            const usuarioTexto = item.usuario && item.usuario.trim() !== "" ? item.usuario.trim() : "(Sin usuario asignado)";
            
            const diasLower = (item.dias || "Hoy").trim().toLowerCase();
            let fraseVence = "vence hoy.";
            let parentesisFecha = "(hoy)";

            if (diasLower !== "hoy" && diasLower !== "") {
                fraseVence = `vence en ${item.dias}.`;
                parentesisFecha = `(${item.dias})`;
            }

            const pricing = calculateRenewalPricing(item);

            return `*⏰ RECORDATORIO DE VENCIMIENTO ${platUpper}* ⏰\n\n` +
                   `Estimado(a) ${item.cliente}:\n\n` +
                   `Le recordamos que su suscripción de ${platUpper} (${tipoFormateado} - 1 mes) ${fraseVence}\n\n` +
                   `👤 Usuario: ${usuarioTexto}\n` +
                   `📅 Vence el: ${item.vence} ${parentesisFecha}\n\n` +
                   `Para renovar su servicio y evitar la interrupción del mismo, contáctenos por este medio. ¡Con gusto lo ayudaremos!\n\n` +
                   `✨ Gracias por confiar en PANAXTREAMING ✨\n\n` +
                   `*ESTIMADO ${item.cliente} el costo de su renovación el día de hoy es de ${pricing.messageDetail}*`;
        }

        function formatPhoneForWA(rawPhone) {
            let digits = String(rawPhone || "").replace(/\D/g, "");
            if (digits.startsWith("0")) {
                digits = "58" + digits.substring(1);
            } else if (!digits.startsWith("58") && digits.length === 10) {
                digits = "58" + digits;
            }
            return digits;
        }

        function getCurrentTimestamp() {
            const now = new Date();
            const pad = (n) => String(n).padStart(2, "0");
            const day = pad(now.getDate());
            const month = pad(now.getMonth() + 1);
            const year = now.getFullYear();
            let hours = now.getHours();
            const minutes = pad(now.getMinutes());
            const ampm = hours >= 12 ? "PM" : "AM";
            hours = hours % 12;
            hours = hours ? hours : 12;
            return `${day}/${month}/${year} ${pad(hours)}:${minutes} ${ampm}`;
        }

        function copyTextToClipboard(text) {
            const textArea = document.createElement("textarea");
            textArea.value = text;
            textArea.style.position = "fixed";
            textArea.style.left = "-9999px";
            document.body.appendChild(textArea);
            textArea.focus();
            textArea.select();
            try {
                document.execCommand("copy");
            } catch (err) {
                console.error("Error copiando:", err);
            }
            document.body.removeChild(textArea);
        }

        async function handleCopyAndSendWA(id, forceOnlyCopy = false) {
            const strId = String(id);
            const idx = clients.findIndex(c => String(c.id) === strId);
            if (idx === -1) return;

            const item = clients[idx];
            const message = buildWhatsAppMessage(item);

            copyTextToClipboard(message);

            const timestamp = getCurrentTimestamp();
            clients[idx].fechaContacto = timestamp;
            renderTable();

            if (currentUser && db) {
                try {
                    await updateDoc(doc(getClientsCollectionRef(), strId), {
                        fechaContacto: timestamp
                    });
                } catch (e) {
                    console.error("Error actualizando hora de contacto en línea:", e);
                }
            }

            showToast(`✅ Mensaje copiado y hora guardada (${timestamp}) para ${item.cliente}`, "success");

            const shouldOpenWA = document.getElementById("openWaToggle").checked;
            if (shouldOpenWA && !forceOnlyCopy) {
                const waPhone = formatPhoneForWA(item.telefono);
                const encodedMsg = encodeURIComponent(message);
                const waUrl = `https://wa.me/${waPhone}?text=${encodedMsg}`;
                window.open(waUrl, "_blank");
            }
        }

        // =========================================================================
        // 4. RENDERIZADO DE LA TABLA Y ACTUALIZACIÓN EN TIEMPO REAL
        // =========================================================================
        function renderTable() {
            const tbody = document.getElementById("clientsTableBody");
            const emptyState = document.getElementById("emptyState");
            const searchQuery = document.getElementById("searchInput").value.toLowerCase().trim();
            const platformFilter = document.getElementById("filterPlatform").value;
            const statusFilter = document.getElementById("filterStatus").value;

            const filtered = clients.filter(c => {
                const matchSearch =
                    c.cliente.toLowerCase().includes(searchQuery) ||
                    c.telefono.toLowerCase().includes(searchQuery) ||
                    (c.usuario && c.usuario.toLowerCase().includes(searchQuery));
                const matchPlatform = platformFilter === "ALL" || c.plataforma.toLowerCase() === platformFilter.toLowerCase();
                const matchStatus = statusFilter === "ALL" || c.estado === statusFilter;
                return matchSearch && matchPlatform && matchStatus;
            });

            updateStats();

            if (filtered.length === 0) {
                tbody.innerHTML = "";
                emptyState.classList.remove("hidden");
                return;
            }

            emptyState.classList.add("hidden");

            tbody.innerHTML = filtered.map((item, index) => {
                let rowClass = "bg-white hover:bg-slate-50/90 transition-colors";
                let selectClass = "bg-amber-50 text-amber-800 border-amber-300 font-semibold";

                if (item.estado === "Renovada") {
                    rowClass = "bg-emerald-100/85 hover:bg-emerald-100 text-emerald-950 transition-colors";
                    selectClass = "bg-emerald-600 text-white border-emerald-700 font-bold shadow-sm";
                } else if (item.estado === "No renovó") {
                    rowClass = "bg-rose-100/85 hover:bg-rose-100 text-rose-950 transition-colors";
                    selectClass = "bg-rose-600 text-white border-rose-700 font-bold shadow-sm";
                }

                let platBadge = "bg-indigo-100 text-indigo-800";
                const pLow = item.plataforma.toLowerCase();
                if (pLow.includes("stella")) platBadge = "bg-amber-100 text-amber-800 border border-amber-300/60";
                else if (pLow.includes("panax")) platBadge = "bg-purple-100 text-purple-800 border border-purple-300/60";
                else if (pLow.includes("flujo")) platBadge = "bg-cyan-100 text-cyan-800 border border-cyan-300/60";
                else if (pLow.includes("netflix")) platBadge = "bg-red-100 text-red-800 border border-red-300/60";
                else if (pLow.includes("amazon")) platBadge = "bg-sky-100 text-sky-800 border border-sky-300/60";

                const isFull = item.tipo.toLowerCase().includes("completa");
                const tipoBadge = isFull
                    ? "bg-orange-100 text-orange-800 border border-orange-200"
                    : "bg-slate-100 text-slate-700 border border-slate-200";

                const pricing = calculateRenewalPricing(item);
                const safeId = escapeHtml(String(item.id));

                return `
                    <tr class="${rowClass}">
                        <td class="py-3 px-3 text-center text-xs font-bold opacity-60">${index + 1}</td>
                        <td class="py-3 px-3 font-bold">${escapeHtml(item.cliente)}</td>
                        <td class="py-3 px-3">
                            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-semibold ${platBadge}">
                                <span class="w-1.5 h-1.5 rounded-full bg-current"></span>
                                ${escapeHtml(item.plataforma)}
                            </span>
                        </td>
                        <td class="py-3 px-3">
                            <span class="inline-block px-2.5 py-1 rounded-lg text-xs font-medium ${tipoBadge}">
                                ${escapeHtml(item.tipo)}
                            </span>
                        </td>
                        <td class="py-3 px-3 whitespace-nowrap">
                            <div class="inline-flex flex-col bg-white/90 border border-slate-200/90 rounded-xl px-2.5 py-1 shadow-2xs">
                                <span class="text-xs font-extrabold text-slate-900">${escapeHtml(pricing.badgeText)}</span>
                                <span class="text-[10px] font-medium text-slate-500">${escapeHtml(pricing.subBadgeText)}</span>
                            </div>
                        </td>
                        <td class="py-3 px-3">
                            <input
                                type="text"
                                value="${escapeHtml(item.usuario || "")}"
                                onchange="updateUsuario('${safeId}', this.value)"
                                placeholder="Escribir usuario..."
                                class="w-full px-2.5 py-1.5 text-xs font-medium bg-white/90 border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 text-slate-800"
                            >
                        </td>
                        <td class="py-3 px-3 text-xs font-semibold whitespace-nowrap">${escapeHtml(item.vence)}</td>
                        <td class="py-3 px-3 text-center">
                            <span class="text-xs font-bold px-2 py-0.5 rounded-md bg-white/70 border border-slate-200/80">${escapeHtml(item.dias)}</span>
                        </td>
                        <td class="py-3 px-3 font-mono text-xs font-semibold whitespace-nowrap">${escapeHtml(item.telefono)}</td>
                        <td class="py-3 px-3 text-center">
                            <button
                                onclick="handleCopyAndSendWA('${safeId}')"
                                class="inline-flex items-center justify-center gap-1.5 bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white text-xs font-bold px-3 py-2 rounded-xl shadow-sm transition cursor-pointer whitespace-nowrap"
                                title="Copia el mensaje personalizado, registra fecha/hora y abre WhatsApp"
                            >
                                <i data-lucide="send" class="w-3.5 h-3.5"></i>
                                <span>Copiar y Enviar WA</span>
                            </button>
                        </td>
                        <td class="py-3 px-3 text-xs whitespace-nowrap">
                            ${item.fechaContacto
                                ? `<span class="inline-flex items-center gap-1 font-semibold text-indigo-900 bg-white/80 px-2.5 py-1 rounded-lg border border-indigo-200/80">
                                     <i data-lucide="check" class="w-3 h-3 text-emerald-600"></i>
                                     ${escapeHtml(item.fechaContacto)}
                                   </span>`
                                : `<span class="text-slate-400 italic">Sin contactar</span>`
                            }
                        </td>
                        <td class="py-3 px-3">
                            <select
                                onchange="updateEstado('${safeId}', this.value)"
                                class="w-full text-xs rounded-xl px-2.5 py-1.5 border cursor-pointer focus:outline-none focus:ring-2 focus:ring-indigo-500 transition ${selectClass}"
                            >
                                <option value="Pendiente" ${item.estado === "Pendiente" ? "selected" : ""} class="bg-white text-slate-800">⏳ Pendiente</option>
                                <option value="Renovada" ${item.estado === "Renovada" ? "selected" : ""} class="bg-white text-emerald-700 font-bold">✅ Renovada</option>
                                <option value="No renovó" ${item.estado === "No renovó" ? "selected" : ""} class="bg-white text-rose-700 font-bold">❌ No renovó</option>
                            </select>
                        </td>
                        <td class="py-3 px-3 text-center">
                            <div class="flex items-center justify-center gap-1">
                                <button onclick="openPreviewModal('${safeId}')" class="p-1.5 text-slate-600 hover:text-indigo-600 hover:bg-white/80 rounded-lg transition" title="Ver mensaje generado">
                                    <i data-lucide="eye" class="w-4 h-4"></i>
                                </button>
                                <button onclick="deleteClient('${safeId}')" class="p-1.5 text-slate-400 hover:text-rose-600 hover:bg-white/80 rounded-lg transition" title="Eliminar fila">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </div>
                        </td>
                    </tr>
                `;
            }).join("");

            lucide.createIcons();
        }

        async function updateUsuario(id, newValue) {
            const strId = String(id);
            const idx = clients.findIndex(c => String(c.id) === strId);
            if (idx !== -1) {
                const cleanVal = newValue.trim();
                clients[idx].usuario = cleanVal;
                if (currentUser && db) {
                    try {
                        await updateDoc(doc(getClientsCollectionRef(), strId), { usuario: cleanVal });
                        showToast(`Usuario guardado en línea para ${clients[idx].cliente}`, "info");
                    } catch (e) {
                        console.error("Error guardando usuario:", e);
                    }
                }
            }
        }

        async function updateEstado(id, newEstado) {
            const strId = String(id);
            const idx = clients.findIndex(c => String(c.id) === strId);
            if (idx !== -1) {
                clients[idx].estado = newEstado;
                renderTable();
                if (currentUser && db) {
                    try {
                        await updateDoc(doc(getClientsCollectionRef(), strId), { estado: newEstado });
                    } catch (e) {
                        console.error("Error actualizando estado:", e);
                    }
                }
            }
        }

        function updateStats() {
            document.getElementById("statTotal").textContent = clients.length;
            document.getElementById("statRenovada").textContent = clients.filter(c => c.estado === "Renovada").length;
            document.getElementById("statNoRenovo").textContent = clients.filter(c => c.estado === "No renovó").length;
            document.getElementById("statPendiente").textContent = clients.filter(c => c.estado === "Pendiente").length;
        }

        function updatePlatformFilterOptions() {
            const select = document.getElementById("filterPlatform");
            const currentVal = select.value;
            const defaultPlatforms = ["Panaxtreaming", "StellaTV", "Flujo TV", "Netflix", "Amazon Prime"];
            const platforms = [...new Set([...defaultPlatforms, ...clients.map(c => c.plataforma)])].filter(Boolean);
            select.innerHTML = `<option value="ALL">Todas las Plataformas</option>` +
                platforms.map(p => `<option value="${escapeHtml(p)}">${escapeHtml(p)}</option>`).join("");
            if (platforms.includes(currentVal)) select.value = currentVal;
        }

        function resetFilters() {
            document.getElementById("searchInput").value = "";
            document.getElementById("filterPlatform").value = "ALL";
            document.getElementById("filterStatus").value = "ALL";
            renderTable();
        }

        // =========================================================================
        // 5. EXTRACCIÓN CON GEMINI IA DESDE CAPTURAS DE PANTALLA
        // =========================================================================
        document.getElementById("screenshotInput").addEventListener("change", async (e) => {
            if (e.target.files && e.target.files.length > 0) {
                await processImageFiles(Array.from(e.target.files));
                e.target.value = "";
            }
        });

        function setupDragAndPaste() {
            const dropZone = document.getElementById("dropZone");

            ["dragenter", "dragover"].forEach(evtName => {
                dropZone.addEventListener(evtName, (e) => {
                    e.preventDefault();
                    dropZone.classList.add("drop-active");
                });
            });

            ["dragleave", "drop"].forEach(evtName => {
                dropZone.addEventListener(evtName, (e) => {
                    e.preventDefault();
                    dropZone.classList.remove("drop-active");
                });
            });

            dropZone.addEventListener("drop", async (e) => {
                const files = Array.from(e.dataTransfer.files).filter(f => f.type.startsWith("image/"));
                if (files.length > 0) {
                    await processImageFiles(files);
                }
            });

            window.addEventListener("paste", async (e) => {
                if (e.target.tagName === "INPUT" || e.target.tagName === "TEXTAREA") return;
                const items = Array.from(e.clipboardData?.items || []);
                const imageFiles = items
                    .filter(item => item.type.startsWith("image/"))
                    .map(item => item.getAsFile())
                    .filter(Boolean);
                if (imageFiles.length > 0) {
                    await processImageFiles(imageFiles);
                }
            });
        }

        function fileToBase64(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => {
                    const base64 = reader.result.split(",")[1];
                    resolve({ base64, mimeType: file.type || "image/png" });
                };
                reader.onerror = reject;
                reader.readAsDataURL(file);
            });
        }

        async function processImageFiles(files) {
            const loader = document.getElementById("aiLoader");
            const loaderText = document.getElementById("aiLoaderText");
            loader.classList.remove("hidden");

            let totalAdded = 0;
            let totalDuplicates = 0;

            try {
                let maxOrder = clients.reduce((max, c) => Math.max(max, Number(c.orderIndex) || 0), 0);
                const batch = currentUser && db ? writeBatch(db) : null;

                for (let i = 0; i < files.length; i++) {
                    loaderText.textContent = `Analizando captura ${i + 1} de ${files.length} con Gemini IA...`;
                    const { base64, mimeType } = await fileToBase64(files[i]);
                    const extractedList = await extractClientsFromImageWithGemini(base64, mimeType);

                    extractedList.forEach(row => {
                        const cleanCliente = (row.cliente || "").trim();
                        const cleanPlat = (row.plataforma || "Panaxtreaming").trim();
                        const cleanTel = (row.telefono || "").trim();

                        if (!cleanCliente) return;

                        const exists = clients.some(c =>
                            c.cliente.toLowerCase() === cleanCliente.toLowerCase() &&
                            c.plataforma.toLowerCase() === cleanPlat.toLowerCase() &&
                            c.telefono.replace(/\D/g, "") === cleanTel.replace(/\D/g, "")
                        );

                        if (exists) {
                            totalDuplicates++;
                        } else {
                            maxOrder++;
                            const newId = `${Date.now()}_${maxOrder}`;
                            const newClient = {
                                id: newId,
                                orderIndex: maxOrder,
                                cliente: cleanCliente,
                                plataforma: cleanPlat,
                                tipo: (row.tipo || "Pantalla").trim(),
                                usuario: (row.usuario || "").trim(),
                                vence: normalizeDateText(row.vence || "04/12/2026"),
                                dias: (row.dias || "Hoy").trim(),
                                telefono: cleanTel,
                                recordatorios: (row.recordatorios || "").trim(),
                                fechaContacto: "",
                                estado: "Pendiente"
                            };
                            clients.push(newClient);
                            if (batch) {
                                batch.set(doc(getClientsCollectionRef(), newId), newClient);
                            }
                            totalAdded++;
                        }
                    });
                }

                if (batch && totalAdded > 0) {
                    await batch.commit();
                }

                updatePlatformFilterOptions();
                renderTable();

                if (totalAdded > 0) {
                    showToast(`🎉 ¡${totalAdded} cliente(s) nuevos guardados en línea! ${totalDuplicates > 0 ? `(${totalDuplicates} ya existían)` : ""}`, "success");
                } else if (totalDuplicates > 0) {
                    showToast(`ℹ️ Todos los clientes de la captura (${totalDuplicates}) ya estaban en la tabla.`, "info");
                } else {
                    showToast("⚠️ No se detectaron filas de clientes en la imagen.", "warning");
                }
            } catch (error) {
                console.error("Error procesando captura:", error);
                showToast("❌ Error al analizar la captura con IA. Verifica tu conexión e intenta de nuevo.", "error");
            } finally {
                loader.classList.add("hidden");
            }
        }

        function normalizeDateText(dateStr) {
            const months = {
                "ene": "01", "feb": "02", "mar": "03", "abr": "04",
                "may": "05", "jun": "06", "jul": "07", "ago": "08",
                "sep": "09", "oct": "10", "nov": "11", "dic": "12"
            };
            const match = dateStr.toLowerCase().match(/(\d{1,2})\s*([a-z]{3})\.?\s*(\d{4})/);
            if (match) {
                const d = match[1].padStart(2, "0");
                const m = months[match[2]] || "12";
                const y = match[3];
                return `${d}/${m}/${y}`;
            }
            return dateStr;
        }

        async function extractClientsFromImageWithGemini(base64ImageData, mimeType) {
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const prompt = `Analiza esta captura de pantalla de un sistema de gestión de vencimientos de cuentas de streaming (como StellaTV, Panaxtreaming, Flujo TV, Netflix, Amazon Prime).
Extrae TODAS las filas de clientes visibles de arriba hacia abajo manteniendo exactamente el mismo orden.
Para cada fila extrae:
- cliente: nombre completo exacto tal como aparece
- plataforma: nombre de la plataforma (ej. StellaTV, Panaxtreaming, Flujo TV, Netflix, Amazon Prime)
- tipo: tipo de suscripción (ej. Pantalla, Pantalla (2x), Cuenta completa, Cuenta completa (4x), Cuenta VIP)
- vence: fecha de vencimiento formateada como DD/MM/YYYY (por ejemplo si dice "04 dic. 2026" devuelve "04/12/2026")
- dias: texto de la columna días (ej. "Hoy", "1 d", etc.)
- telefono: número de teléfono exacto tal como aparece (conservando ceros iniciales o guiones)
- recordatorios: resumen breve de los recordatorios (ej. "Correo 03/12 | WA 03/12" o "Sin recordatorios")`;

            const payload = {
                contents: [
                    {
                        role: "user",
                        parts: [
                            { text: prompt },
                            {
                                inlineData: {
                                    mimeType: mimeType,
                                    data: base64ImageData
                                }
                            }
                        ]
                    }
                ],
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                cliente: { type: "STRING" },
                                plataforma: { type: "STRING" },
                                tipo: { type: "STRING" },
                                vence: { type: "STRING" },
                                dias: { type: "STRING" },
                                telefono: { type: "STRING" },
                                recordatorios: { type: "STRING" }
                            },
                            required: ["cliente", "plataforma", "tipo", "vence", "dias", "telefono"]
                        }
                    }
                }
            };

            const delays = [1000, 2000, 4000];
            for (let attempt = 0; attempt <= delays.length; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: "POST",
                        headers: { "Content-Type": "application/json" },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) throw new Error(`HTTP ${response.status}`);
                    const result = await response.json();
                    const jsonText = result.candidates?.[0]?.content?.parts?.[0]?.text || "[]";
                    return JSON.parse(jsonText);
                } catch (err) {
                    if (attempt === delays.length) throw err;
                    await new Promise(res => setTimeout(res, delays[attempt]));
                }
            }
            return [];
        }

        // =========================================================================
        // 6. EXPORTAR A EXCEL (.XLSX) COMPLETO PARA SUBIR A GOOGLE DRIVE
        // =========================================================================
        function exportToExcel() {
            const rows = clients.map((c, idx) => {
                const pricing = calculateRenewalPricing(c);
                return {
                    "N°": idx + 1,
                    "CLIENTE": c.cliente,
                    "PLATAFORMA": c.plataforma,
                    "TIPO": c.tipo,
                    "COSTO ESTIMADO": `${pricing.badgeText} (${pricing.subBadgeText})`,
                    "USUARIO": c.usuario || "",
                    "VENCE": c.vence,
                    "DÍAS": c.dias,
                    "TELÉFONO": c.telefono,
                    "FECHA Y HORA CONTACTO": c.fechaContacto || "Sin contactar",
                    "ESTADO DE RENOVACIÓN": c.estado,
                    "MENSAJE WHATSAPP GENERADO": buildWhatsAppMessage(c)
                };
            });

            const worksheet = XLSX.utils.json_to_sheet(rows);
            worksheet["!cols"] = [
                { wch: 5 },
                { wch: 30 },
                { wch: 16 },
                { wch: 22 },
                { wch: 24 },
                { wch: 18 },
                { wch: 13 },
                { wch: 8 },
                { wch: 16 },
                { wch: 24 },
                { wch: 22 },
                { wch: 65 }
            ];

            const workbook = XLSX.utils.book_new();
            XLSX.utils.book_append_sheet(workbook, worksheet, "Control Renovaciones");

            const summaryData = [
                { "ESTADO": "Renovada", "CANTIDAD": clients.filter(c => c.estado === "Renovada").length },
                { "ESTADO": "No renovó", "CANTIDAD": clients.filter(c => c.estado === "No renovó").length },
                { "ESTADO": "Pendiente", "CANTIDAD": clients.filter(c => c.estado === "Pendiente").length },
                { "ESTADO": "TOTAL GENERAL", "CANTIDAD": clients.length }
            ];
            const summarySheet = XLSX.utils.json_to_sheet(summaryData);
            summarySheet["!cols"] = [{ wch: 22 }, { wch: 14 }];
            XLSX.utils.book_append_sheet(workbook, summarySheet, "Resumen");

            const todayStr = new Date().toISOString().slice(0, 10);
            XLSX.writeFile(workbook, `Control_Renovaciones_PANAXTREAMING_${todayStr}.xlsx`);
            showToast("📊 Excel descargado. Ya puedes arrastrarlo a tu Google Drive.", "success");
        }

        // =========================================================================
        // 7. MODALES, RESPALDO JSON Y GESTIÓN DE JORNADAS EN LÍNEA
        // =========================================================================
        function openPreviewModal(id) {
            const item = clients.find(c => String(c.id) === String(id));
            if (!item) return;
            document.getElementById("previewMessageContent").textContent = buildWhatsAppMessage(item);
            const btn = document.getElementById("previewCopyBtn");
            btn.onclick = () => {
                handleCopyAndSendWA(id, true);
                closeModal("previewModal");
            };
            showModal("previewModal");
        }

        function openAddModal() {
            showModal("addModal");
        }

        function openBackupModal() {
            showModal("backupModal");
        }

        function showModal(id) {
            const el = document.getElementById(id);
            el.classList.remove("hidden");
            el.classList.add("flex");
        }

        function closeModal(id) {
            const el = document.getElementById(id);
            el.classList.add("hidden");
            el.classList.remove("flex");
        }

        async function handleAddClient(e) {
            e.preventDefault();
            const minOrder = clients.reduce((min, c) => Math.min(min, Number(c.orderIndex) || 1), 1);
            const newId = String(Date.now());
            const newClient = {
                id: newId,
                orderIndex: minOrder - 1,
                cliente: document.getElementById("newCliente").value.trim(),
                plataforma: document.getElementById("newPlataforma").value,
                tipo: document.getElementById("newTipo").value,
                usuario: document.getElementById("newUsuario").value.trim(),
                vence: document.getElementById("newVence").value.trim(),
                dias: document.getElementById("newDias").value.trim() || "Hoy",
                telefono: document.getElementById("newTelefono").value.trim(),
                recordatorios: "Manual",
                fechaContacto: "",
                estado: "Pendiente"
            };

            if (currentUser && db) {
                try {
                    await setDoc(doc(getClientsCollectionRef(), newId), newClient);
                } catch (err) {
                    console.error("Error guardando cliente:", err);
                }
            } else {
                clients.unshift(newClient);
                renderTable();
            }

            e.target.reset();
            closeModal("addModal");
            showToast("✅ Nuevo cliente guardado en línea para todo el equipo.", "success");
        }

        async function deleteClient(id) {
            const strId = String(id);
            if (currentUser && db) {
                try {
                    await deleteDoc(doc(getClientsCollectionRef(), strId));
                } catch (e) {
                    console.error("Error eliminando cliente:", e);
                }
            } else {
                clients = clients.filter(c => String(c.id) !== strId);
                renderTable();
            }
            showToast("🗑️ Registro eliminado de la lista compartida.", "info");
        }

        async function clearForNewDay() {
            if (currentUser && db) {
                try {
                    const snap = await getDocs(getClientsCollectionRef());
                    const batch = writeBatch(db);
                    snap.forEach(d => batch.delete(d.ref));
                    await batch.commit();
                } catch (e) {
                    console.error("Error vaciando jornada:", e);
                }
            } else {
                clients = [];
                renderTable();
            }
            showToast("📅 Jornada vaciada en línea. Sube nuevas capturas para comenzar.", "info");
        }

        async function restoreInitial38() {
            if (currentUser && db) {
                try {
                    const snap = await getDocs(getClientsCollectionRef());
                    const batch = writeBatch(db);
                    snap.forEach(d => batch.delete(d.ref));
                    INITIAL_CLIENTS.forEach(item => {
                        batch.set(doc(getClientsCollectionRef(), String(item.id)), item);
                    });
                    await batch.commit();
                } catch (e) {
                    console.error("Error restaurando 38 iniciales:", e);
                }
            } else {
                clients = JSON.parse(JSON.stringify(INITIAL_CLIENTS));
                updatePlatformFilterOptions();
                renderTable();
            }
            showToast("🔄 Se han restaurado los 38 clientes iniciales en línea.", "success");
        }

        function downloadJsonBackup() {
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(clients, null, 2));
            const a = document.createElement("a");
            a.setAttribute("href", dataStr);
            a.setAttribute("download", `Respaldo_PANAXTREAMING_${new Date().toISOString().slice(0, 10)}.json`);
            document.body.appendChild(a);
            a.click();
            a.remove();
            showToast("💾 Respaldo JSON descargado.", "success");
        }

        async function restoreJsonBackup(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = async (e) => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    if (Array.isArray(parsed)) {
                        if (currentUser && db) {
                            const snap = await getDocs(getClientsCollectionRef());
                            const batch = writeBatch(db);
                            snap.forEach(d => batch.delete(d.ref));
                            parsed.forEach((item, idx) => {
                                const docId = String(item.id || `${Date.now()}_${idx}`);
                                batch.set(doc(getClientsCollectionRef(), docId), {
                                    ...item,
                                    id: docId,
                                    orderIndex: item.orderIndex ?? idx + 1
                                });
                            });
                            await batch.commit();
                        } else {
                            clients = parsed;
                            updatePlatformFilterOptions();
                            renderTable();
                        }
                        closeModal("backupModal");
                        showToast(`✅ Respaldo cargado en línea (${parsed.length} registros).`, "success");
                    }
                } catch (err) {
                    showToast("❌ Archivo JSON inválido.", "error");
                }
            };
            reader.readAsText(file);
            event.target.value = "";
        }

        // =========================================================================
        // 8. UTILIDADES UI
        // =========================================================================
        function escapeHtml(text) {
            const div = document.createElement("div");
            div.textContent = text ?? "";
            return div.innerHTML;
        }

        function showToast(message, type = "info") {
            const container = document.getElementById("toastContainer");
            const toast = document.createElement("div");

            let colors = "bg-slate-900 text-white border-slate-700";
            if (type === "success") colors = "bg-emerald-700 text-white border-emerald-600";
            else if (type === "error") colors = "bg-rose-700 text-white border-rose-600";
            else if (type === "warning") colors = "bg-amber-600 text-white border-amber-500";

            toast.className = `${colors} border px-4 py-3 rounded-xl shadow-xl text-xs sm:text-sm font-medium max-w-md pointer-events-auto transition-all duration-300 transform translate-y-0 opacity-100`;
            toast.textContent = message;

            container.appendChild(toast);
            setTimeout(() => {
                toast.classList.add("opacity-0", "translate-y-2");
                setTimeout(() => toast.remove(), 300);
            }, 4000);
        }

        window.handleBcvRateChange = handleBcvRateChange;
        window.handleCopyAndSendWA = handleCopyAndSendWA;
        window.renderTable = renderTable;
        window.updateUsuario = updateUsuario;
        window.updateEstado = updateEstado;
        window.resetFilters = resetFilters;
        window.openPreviewModal = openPreviewModal;
        window.openAddModal = openAddModal;
        window.openBackupModal = openBackupModal;
        window.closeModal = closeModal;
        window.handleAddClient = handleAddClient;
        window.deleteClient = deleteClient;
        window.clearForNewDay = clearForNewDay;
        window.restoreInitial38 = restoreInitial38;
        window.downloadJsonBackup = downloadJsonBackup;
        window.restoreJsonBackup = restoreJsonBackup;
        window.exportToExcel = exportToExcel;
    </script>
</body>
</html>
```[cite: 1]
