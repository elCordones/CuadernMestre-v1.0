# Cuaderno del Profesorado (CuadernMestre v1.0) - Estat i Documentació

## 1. Descripció i Especificacions del Projecte
- **Objectiu principal**: Aplicació web local per a la gestió acadèmica i avaluació competencial del professorat d'acord amb la LOMLOE. Permet gestionar qualificacions, vincular tasques a elements curriculars (criteris d'avaluació, competències específiques, competències clau i descriptors operatius), aplicar instruments d'avaluació, planificar unitats didàctiques, portar el diari de classe i consultar el calendari, mantenint totes les dades 100% en local al navegador de l'usuari.
- **Públic destinatari / Usuaris**: Professorat / docents (gestió de cursos, matèries, grups d'alumnat amb etiquetes ACNEAE, qualificacions i programació).
- **Stack tecnològic**:
  - React `^19.2.0` i React DOM `^19.2.0`
  - TypeScript `~5.8.2`
  - Vite `^6.2.0` (`@vitejs/plugin-react` `^5.0.0`, servidor local al port `3000`)
  - Tailwind CSS (carregat via CDN a `index.html`)
  - `sql.js` (`1.10.3` via CDN) combinat amb `IndexedDB` (`gradebook-sqlite-db`) per a la persistència local de la base de dades SQLite al navegador
  - `@google/genai` `^1.26.0` (integració configurada amb `GEMINI_API_KEY` a `vite.config.ts`)
- **Arquitectura i fitxers clau**:
  - `index.html`: Punt d'entrada HTML, càrrega de Tailwind CSS, font Inter i `sql.js`.
  - `index.tsx`: Muntatge de l'aplicació React.
  - `App.tsx`: Component principal, definició de `AppState`, hook `useDatabase` (inicialització de `sql.js` i persistència a `IndexedDB`) i coordinació de vistes principals.
  - `types.ts`: Definició dels tipus TypeScript per al model LOMLOE (`KeyCompetence`, `OperationalDescriptor`, `SpecificCompetence`, `EvaluationCriterion`), instruments d'avaluació (`Checklist`, `RatingScale`, `Rubric`), tasques (`Assignment`), notes (`Grade`), cursos (`Course`), unitats de programació (`ProgrammingUnit`) i classes (`ClassData`, `Student`).
  - `constants.ts`: Dades inicials i configuració acadèmica per defecte.
  - `services/gradeCalculations.ts`: Lògica de càlcul de qualificacions i ponderacions.
  - `components/`: 30 components de la interfície (incloent `GradebookTable.tsx`, `CalendarView.tsx`, `ClassJournal.tsx`, vistes d'assoliment de criteris/competències/descriptors, gestors de currículum, programació, instruments d'avaluació, modals d'ajustaments i exportació).
  - `README.md` i `MANUAL_USUARIO.md`: Guia d'instal·lació multiplataforma (Windows, macOS, Linux, ChromeOS) i manual complet d'usuari amb captures a `screenshots/`.

## 2. Estat Actual i Punt de Control (Darrera activitat al repositori: 2026-02-09)
- **Estat general**: Funcional (versió v1.0 documentada amb manual d'usuari, captures de pantalla i entorn Vite llest per executar amb `npm install` i `npm run dev`).
- **Funcionalitats implementades observades al codi i documentació**:
  - [x] Persistència 100% local mitjançant SQLite (`sql.js`) emmagatzemat a `IndexedDB` (`App.tsx`).
  - [x] Quadern de qualificacions amb càlculs ponderats (`GradebookTable.tsx`, `services/gradeCalculations.ts`).
  - [x] Informes d'assoliment per criteris d'avaluació, competències específiques, competències clau i descriptors operatius (`CriteriaAchievement.tsx`, `SpecificCompetenceAchievement.tsx`, `KeyCompetenceAchievement.tsx`, `DescriptorAchievement.tsx`).
  - [x] Instruments d'avaluació: qualificació directa, llistes de control, escales de valoració i rúbriques (`EvaluationToolManager.tsx`, `types.ts`).
  - [x] Calendari (mes, setmana, dia) i diari de classe (`CalendarView.tsx`, `ClassJournal.tsx`).
  - [x] Gestió de cursos, matèries, classes, alumnat (amb etiquetes ACNEAE), horari setmanal, currículum, planificació d'UD i còpies de seguretat/exportació (`SettingsModal.tsx`, `CurriculumManager.tsx`, `ProgrammingManager.tsx`, `ProgrammingGenerationModal.tsx`, `ExportModal.tsx`).
  - [x] Documentació d'usuari (`README.md`, `MANUAL_USUARIO.md` i captures a `screenshots/`).
- **Punt exacte on ens hem quedat**:
  - El darrer commit registrat al repositori Git és `0a442c5` (`Update screenshot for course configuration in README`, del 2026-02-09), precedit per l'actualització de captures de pantalla de configuració de curs (`screenshots/ajustes-confcurso1.png`). L'arbre de treball de Git es troba net i sense canvis pendents.
- **Decisions tècniques i incidències conegudes**:
  - La base de dades SQLite es desa serialitzada dins d'`IndexedDB` al navegador local; tal com s'indica al `README.md`, les dades estan vinculades al navegador i equip concret, per la qual cosa es recomana fer exportacions o còpies de seguretat periòdiques.
  - No hi ha suite de tests automatitzats configurada a `package.json` (només scripts `dev`, `build` i `preview`).

## 3. Full de Ruta d'Implementació (Roadmap / Propers Passos)
- **Tasques immediates per a la següent sessió**:
  - [ ] Verificar l'arrencada i compilació de producció (`npm run build`) en cas d'introduir nous canvis.
  - [ ] Confirmar amb l'usuari quines noves funcionalitats, millores o correccions es volen prioritzar sobre la v1.0.
- **Millores futures i backlog**:
  - [ ] Afegir proves automatitzades per als càlculs de qualificacions (`services/gradeCalculations.ts`) i la persistència.
  - [ ] Avaluar la migració de dependències carregades per CDN (`tailwindcss`, `sql.js`) a paquets locals si es vol garantir el funcionament completament fora de línia sense connexió inicial.
