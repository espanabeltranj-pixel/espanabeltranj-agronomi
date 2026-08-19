<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ingeniería Agronómica | Mi Carrera Profesional - Tu Nombre</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #2e7d32;
            --primary-dark: #1b5e20;
            --accent: #81c784;
            --light: #f1f8e9;
            --dark: #1a1a1a;
            --gray: #555;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: var(--dark);
            background: #fafafa;
        }
        header {
            background: linear-gradient(rgba(0,0,0,0.55), rgba(0,0,0,0.55)),
                        url('https://images.unsplash.com/photo-1500937386664-56d1dfef3035?w=1600') center/cover;
            color: white;
            padding: 100px 20px 80px;
            text-align: center;
        }
        header h1 {
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 10px;
            text-shadow: 0 2px 10px rgba(0,0,0,0.4);
        }
        header p {
            font-size: 1.3rem;
            opacity: 0.95;
        }
        nav {
            background: var(--primary);
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.15);
        }
        nav ul {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            list-style: none;
            max-width: 1200px;
            margin: 0 auto;
        }
        nav a {
            color: white;
            text-decoration: none;
            padding: 16px 22px;
            display: block;
            font-weight: 500;
            transition: background 0.3s;
        }
        nav a:hover { background: var(--primary-dark); }
        section {
            max-width: 1100px;
            margin: 0 auto;
            padding: 70px 25px;
        }
        h2 {
            color: var(--primary-dark);
            font-size: 2.2rem;
            margin-bottom: 25px;
            position: relative;
            padding-bottom: 12px;
        }
        h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 70px;
            height: 4px;
            background: var(--accent);
        }
        .card {
            background: white;
            border-radius: 12px;
            padding: 30px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.07);
            margin-bottom: 30px;
        }
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
        }
        @media (max-width: 768px) {
            .grid-2 { grid-template-columns: 1fr; }
            header h1 { font-size: 2.2rem; }
        }
        img {
            max-width: 100%;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.06);
        }
        th, td {
            padding: 14px 18px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }
        th {
            background: var(--primary);
            color: white;
            font-weight: 600;
        }
        tr:hover { background: #f5f9f5; }
        .job-card {
            border-left: 5px solid var(--primary);
            padding: 20px;
            background: white;
            margin-bottom: 20px;
            border-radius: 0 10px 10px 0;
            box-shadow: 0 3px 12px rgba(0,0,0,0.06);
        }
        footer {
            background: var(--primary-dark);
            color: white;
            text-align: center;
            padding: 30px;
            margin-top: 50px;
        }
        .badge {
            display: inline-block;
            background: var(--accent);
            color: var(--primary-dark);
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-right: 8px;
        }
        .sources {
            font-size: 0.85rem;
            color: var(--gray);
            margin-top: 25px;
            font-style: italic;
        }
    </style>
</head>
<body>

<header>
    <h1>Ingeniería Agronómica</h1>
    <p>Mi Carrera Profesional · Microproyecto 2026</p>
    <p style="margin-top:15px; font-size:1.1rem;">Presentado por: <strong>Tu Nombre</strong></p>
</header>

<nav>
    <ul>
        <li><a href="#quienes">Quiénes Somos</a></li>
        <li><a href="#tests">Tests</a></li>
        <li><a href="#cuestionario">Cuestionario</a></li>
        <li><a href="#oferta">Oferta Laboral</a></li>
        <li><a href="#universidad">Mi Universidad</a></li>
    </ul>
</nav>

<!-- 1. QUIÉNES SOMOS -->
<section id="quienes">
    <h2>1. Quiénes Somos</h2>
    <div class="grid-2">
        <div>
            <img src="https://images.unsplash.com/photo-1625246333195-78d9c38ad449?w=600" alt="Campo agrícola">
        </div>
        <div class="card">
            <p>Soy <strong>Tu Nombre</strong>, estudiante de media vocacional apasionado por la naturaleza, la producción de alimentos y el desarrollo rural de Colombia. Me caracterizo por ser curioso, responsable, analítico y con gran capacidad de trabajo en equipo.</p>
            <p style="margin-top:15px;">Me veo en cinco años como un Ingeniero Agrónomo egresado, trabajando en proyectos de agricultura sostenible, investigación en cultivos tropicales o asesoría técnica a productores, aportando a la seguridad alimentaria y al desarrollo del campo colombiano.</p>
            <p style="margin-top:15px;"><span class="badge">Responsable</span> <span class="badge">Analítico</span> <span class="badge">Apasionado por el agro</span> <span class="badge">Trabajo en equipo</span></p>
        </div>
    </div>
</section>

<!-- 2. TESTS (placeholder) -->
<section id="tests" style="background:#f1f8e9;">
    <h2>2. Resultados de los Tests Digitales</h2>
    <div class="card">
        <p>Aquí se presentarán las gráficas y la explicación de los 4 tests (Estilos de aprendizaje, Inteligencias Múltiples, Dominancia Cerebral y 16 Personalidades).</p>
        <p style="margin-top:15px;"><em>→ Cada integrante del grupo debe subir sus resultados personales y redactar 3-4 párrafos explicativos.</em></p>
        <p style="margin-top:20px; color:var(--primary-dark); font-weight:500;">(Sección lista para que agregues las capturas de pantalla de los tests)</p>
    </div>
</section>

<!-- 3. CUESTIONARIO -->
<section id="cuestionario">
    <h2>3. Cuestionario</h2>
    <table>
        <thead>
            <tr>
                <th>Pregunta</th>
                <th>Respuesta</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>¿Cuál será mi Carrera o Programa Académico?</td>
                <td><strong>Ingeniería Agronómica</strong> (también llamada Agronomía)</td>
            </tr>
            <tr>
                <td>Costo aproximado y duración</td>
                <td>Duración: 10 semestres (5 años).<br>
                    Costo: En universidades públicas (UNAL, UdeA, U. Nariño) depende del estrato (desde casi gratis hasta ~$1.5-3 millones/semestre). En privadas (UDCA) alrededor de $7 millones/semestre.</td>
            </tr>
            <tr>
                <td>¿Cómo la clasificas?</td>
                <td><strong>Profesional universitaria</strong> (título de Ingeniero/a Agrónomo/a)</td>
            </tr>
            <tr>
                <td>¿Por qué creo que esa carrera es para mí?</td>
                <td>Me apasiona el campo, la producción de alimentos, la sostenibilidad y quiero contribuir al desarrollo rural de Colombia. Tengo habilidades en ciencias naturales y gusto por el trabajo práctico.</td>
            </tr>
            <tr>
                <td>Pensum Académico (resumen)</td>
                <td>Ciencias básicas (matemáticas, química, biología, física) + componentes profesionales: suelos, fisiología vegetal, producción de cultivos, fitoprotección, mejoramiento vegetal, economía agraria, prácticas de campo y práctica profesional.</td>
            </tr>
            <tr>
                <td>Universidades en Colombia (principales)</td>
                <td>
                    • Universidad Nacional de Colombia (Bogotá, Medellín, Palmira) – Acreditada Alta Calidad<br>
                    • Universidad de Antioquia<br>
                    • Universidad de Nariño (Acreditada Alta Calidad)<br>
                    • Universidad del Tolima, Universidad de Caldas, UDCA, UNAD, etc.
                </td>
            </tr>
            <tr>
                <td>Acreditación MEN</td>
                <td>Sí. La mayoría de los programas de Ingeniería Agronómica de las universidades públicas tienen Registro Calificado y varios tienen Acreditación de Alta Calidad (ej. UNAL Medellín: Resolución 001128 de 2024; U. Nariño: Resolución 17363 de 2019).</td>
            </tr>
            <tr>
                <td>Ranking QS 2025</td>
                <td>
                    Universidad Nacional de Colombia: #259 mundial (general).<br>
                    En el área de Agricultura y Forestal: UNAL se ubica en el rango 151-200 mundial (QS Subject Rankings 2025).
                </td>
            </tr>
            <tr>
                <td>Énfasis en Ciencias y aporte al país</td>
                <td>Fuerte énfasis en ciencias biológicas, químicas y ambientales. Aporta a la seguridad alimentaria, productividad agrícola sostenible, manejo de suelos y aguas, y desarrollo rural.</td>
            </tr>
            <tr>
                <td>Campos de investigación</td>
                <td>Fitomejoramiento, agroecología, manejo integrado de plagas, suelos y nutrición vegetal, agricultura de precisión, cambio climático y cultivos tropicales.</td>
            </tr>
            <tr>
                <td>Pasos para inscripción</td>
                <td>
                    1. Tener título de bachiller y resultados ICFES.<br>
                    2. Comprar PIN o pagar derechos de inscripción.<br>
                    3. Formalizar inscripción en la página de la universidad.<br>
                    4. Presentar prueba de admisión (si aplica).<br>
                    5. Consultar resultados y matricularse.
                </td>
            </tr>
        </tbody>
    </table>
    <p class="sources">Fuentes: Universidad Nacional de Colombia, SNIES – MEN, QS World University Rankings 2025, sitios oficiales de las universidades.</p>
</section>

<!-- 4. OFERTA LABORAL -->
<section id="oferta" style="background:#f1f8e9;">
    <h2>4. Oferta Laboral</h2>
    
    <h3 style="margin-bottom:20px; color:var(--primary-dark);">Nacional (Colombia)</h3>
    <div class="job-card">
        <strong>Ingeniero Agrónomo – Cultivos de arándano / frutales</strong><br>
        Ubicación: Guasca o aledaños (Cundinamarca)<br>
        Requisito: Experiencia mínima 2 años
    </div>
    <div class="job-card">
        <strong>Ingeniero Agrónomo Comercial</strong><br>
        Ubicación: Mosquera (Cundinamarca)<br>
        Salario aproximado: $2.500.000 – $3.000.000
    </div>
    <div class="job-card">
        <strong>Líder de Palma / Ingeniero Agrónomo</strong><br>
        Ubicación: Yopal (Casanare)<br>
        Salario aproximado: $6.100.000
    </div>

    <h3 style="margin:40px 0 20px; color:var(--primary-dark);">Internacional</h3>
    <div class="job-card">
        <strong>Trabajadores agrícolas (experiencia en frutos rojos y hortalizas)</strong><br>
        País: España (Segovia, Huesca, Lleida, Zaragoza)<br>
        Beneficios: Salario 1.184€ – 1.374€ + vivienda incluida (convocatoria SENA)
    </div>
    <div class="job-card">
        <strong>Profesionales en ciencias agropecuarias / agronomía</strong><br>
        Organismo: FAO Colombia y Naciones Unidas (proyectos de desarrollo rural)<br>
        Modalidad: Presencial y remota
    </div>
    <p class="sources">Fuentes: Computrabajo, elempleo, Opciónempleo, SENA – Agencia Pública de Empleo, FAO Colombia (2025-2026).</p>
</section>

<!-- 5. MI UNIVERSIDAD -->
<section id="universidad">
    <h2>5. Mi Universidad</h2>
    <div class="grid-2">
        <div>
            <img src="https://images.unsplash.com/photo-1562774053-701939374585?w=600" alt="Universidad">
            <p style="margin-top:15px; font-size:0.95rem; color:var(--gray);"><em>Foto de ejemplo – reemplázala por una foto tuya frente a la universidad o facultad que elijas.</em></p>
        </div>
        <div class="card">
            <h3 style="color:var(--primary-dark); margin-bottom:15px;">Universidad Nacional de Colombia</h3>
            <p>Una de las mejores opciones del país para estudiar Ingeniería Agronómica. Programas con Acreditación de Alta Calidad y fuerte componente de investigación y práctica de campo.</p>
            <p style="margin-top:15px;"><strong>Sedes principales:</strong> Bogotá, Medellín y Palmira.</p>
            <p style="margin-top:15px;"><strong>Mapa de ubicación (ejemplo – Sede Bogotá):</strong></p>
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3976.748!2d-74.083!3d4.638!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNMKwMzgnMTYuOCJOIDc0wrAwNCcwMC4wIlc!5e0!3m2!1ses!2sco!4v1620000000000" width="100%" height="250" style="border:0; border-radius:10px; margin-top:10px;" allowfullscreen="" loading="lazy"></iframe>
        </div>
    </div>
</section>

<footer>
    <p><strong>Microproyecto: Mi Carrera Profesional</strong></p>
    <p>Ciclo V · Comunicación · Ámbito: Oralidad</p>
    <p style="margin-top:10px;">Diseñado por: <strong>Tu Nombre</strong> · 2026</p>
</footer>

</body>
</html>
