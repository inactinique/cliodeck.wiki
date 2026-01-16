This document details all modifications needed to complete ClioDesk internationalization.

**Date:** 2026-01-11
**Target Version:** 1.0.0
**Supported Languages:** French (FR), English (EN), German (DE)

---

## 1. Overview

### Current State
- i18next configured and functional
- 3 languages supported (fr, en, de)
- 2 namespaces (common, menu)
- ~42 existing translation keys
- ~50+ hardcoded strings
- Several critical components not translated

### Goals
1. Add all missing keys to translation files
2. Replace all hardcoded texts with `t()` calls
3. Ensure complete FR/EN/DE translation

---

## 2. Translation Keys to Add

### 2.1 Language Section (LanguageConfigSection)

**File:** `src/renderer/src/components/Config/LanguageConfigSection.tsx`

| Key | FR | EN | DE |
|-----|----|----|-----|
| `settings.languageSelector.label` | "Choisir la langue de l'interface" | "Choose the interface language" | "Wählen Sie die Sprache der Benutzeroberfläche" |
| `settings.languageSelector.changeWarning` | "La langue sera appliquée au prochain redémarrage de l'application." | "The language will be applied on next application restart." | "Die Sprache wird beim nächsten Neustart der Anwendung angewendet." |
| `settings.languageSelector.fr` | "Français" | "French" | "Französisch" |
| `settings.languageSelector.en` | "Anglais" | "English" | "Englisch" |
| `settings.languageSelector.de` | "Allemand" | "German" | "Deutsch" |

---

### 2.2 Actions Section (ActionsSection)

**File:** `src/renderer/src/components/Config/ActionsSection.tsx`

| Key | FR | EN | DE |
|-----|----|----|-----|
| `actions.title` | "Actions" | "Actions" | "Aktionen" |
| `actions.dangerZone` | "Zone dangereuse" | "Danger Zone" | "Gefahrenzone" |
| `actions.purgeDatabase.title` | "Purger la base de données" | "Purge Database" | "Datenbank löschen" |
| `actions.purgeDatabase.description` | "Supprime tous les chunks vectoriels et réinitialise les index. Les PDFs devront être réindexés." | "Deletes all vector chunks and resets indexes. PDFs will need to be reindexed." | "Löscht alle Vektor-Chunks und setzt Indizes zurück. PDFs müssen neu indiziert werden." |
| `actions.purgeDatabase.button` | "Purger la base" | "Purge Database" | "Datenbank löschen" |
| `actions.purgeDatabase.confirmTitle` | "ATTENTION - Action irréversible" | "WARNING - Irreversible action" | "WARNUNG - Unwiderrufliche Aktion" |
| `actions.purgeDatabase.confirmMessage` | "Cette action va :\n\n• Supprimer TOUS les embeddings vectoriels\n• Supprimer TOUS les chunks de texte\n• Détruire les index HNSW et BM25\n• Réinitialiser complètement la base vectorielle\n\nVous devrez réindexer TOUS vos PDFs.\n\nTapez 'PURGER' pour confirmer :" | "This action will:\n\n• Delete ALL vector embeddings\n• Delete ALL text chunks\n• Destroy HNSW and BM25 indexes\n• Completely reset the vector database\n\nYou will need to reindex ALL your PDFs.\n\nType 'PURGE' to confirm:" | "Diese Aktion wird:\n\n• ALLE Vektor-Embeddings löschen\n• ALLE Text-Chunks löschen\n• HNSW- und BM25-Indizes zerstören\n• Die Vektordatenbank vollständig zurücksetzen\n\nSie müssen ALLE Ihre PDFs neu indizieren.\n\nGeben Sie 'LÖSCHEN' ein, um zu bestätigen:" |
| `actions.purgeDatabase.finalConfirm` | "Dernière confirmation: Cette action est IRRÉVERSIBLE. Continuer ?" | "Final confirmation: This action is IRREVERSIBLE. Continue?" | "Letzte Bestätigung: Diese Aktion ist UNWIDERRUFLICH. Fortfahren?" |
| `actions.purgeDatabase.purging` | "Purge en cours..." | "Purging..." | "Wird gelöscht..." |
| `actions.purgeDatabase.success` | "Base de données purgée avec succès" | "Database purged successfully" | "Datenbank erfolgreich gelöscht" |
| `actions.purgeDatabase.error` | "Erreur lors de la purge" | "Error during purge" | "Fehler beim Löschen" |
| `actions.purgeDatabase.cancelledNoMatch` | "Purge annulée (texte de confirmation incorrect)" | "Purge cancelled (incorrect confirmation text)" | "Löschen abgebrochen (falscher Bestätigungstext)" |
| `actions.purgeDatabase.cancelled` | "Purge annulée" | "Purge cancelled" | "Löschen abgebrochen" |
| `actions.rebuildIndexes.title` | "Reconstruire les index" | "Rebuild Indexes" | "Indizes neu erstellen" |
| `actions.rebuildIndexes.description` | "Reconstruit les index HNSW et BM25 depuis la base SQLite existante. Utile si les index sont corrompus." | "Rebuilds HNSW and BM25 indexes from existing SQLite database. Useful if indexes are corrupted." | "Erstellt HNSW- und BM25-Indizes aus vorhandener SQLite-Datenbank neu. Nützlich bei beschädigten Indizes." |
| `actions.rebuildIndexes.button` | "Reconstruire" | "Rebuild" | "Neu erstellen" |
| `actions.rebuildIndexes.rebuilding` | "Reconstruction..." | "Rebuilding..." | "Wird neu erstellt..." |
| `actions.rebuildIndexes.success` | "Index reconstruits avec succès" | "Indexes rebuilt successfully" | "Indizes erfolgreich neu erstellt" |
| `actions.rebuildIndexes.error` | "Erreur lors de la reconstruction" | "Error during rebuild" | "Fehler beim Neuerstellen" |
| `actions.optimizeDatabase.title` | "Optimiser la base de données" | "Optimize Database" | "Datenbank optimieren" |
| `actions.optimizeDatabase.description` | "Compacte la base SQLite et optimise les performances. Recommandé après suppression de nombreux documents." | "Compacts SQLite database and optimizes performance. Recommended after deleting many documents." | "Komprimiert SQLite-Datenbank und optimiert die Leistung. Empfohlen nach dem Löschen vieler Dokumente." |
| `actions.optimizeDatabase.button` | "Optimiser" | "Optimize" | "Optimieren" |
| `actions.optimizeDatabase.optimizing` | "Optimisation..." | "Optimizing..." | "Wird optimiert..." |
| `actions.optimizeDatabase.success` | "Base optimisée. Gain: {{saved}}" | "Database optimized. Saved: {{saved}}" | "Datenbank optimiert. Gespart: {{saved}}" |
| `actions.optimizeDatabase.error` | "Erreur lors de l'optimisation" | "Error during optimization" | "Fehler bei der Optimierung" |
| `actions.exportData.title` | "Exporter les données" | "Export Data" | "Daten exportieren" |
| `actions.exportData.description` | "Exporte la configuration et les métadonnées du projet (pas les PDFs)." | "Exports project configuration and metadata (not PDFs)." | "Exportiert Projektkonfiguration und Metadaten (keine PDFs)." |
| `actions.exportData.button` | "Exporter" | "Export" | "Exportieren" |
| `actions.importData.title` | "Importer les données" | "Import Data" | "Daten importieren" |
| `actions.importData.description` | "Importe une configuration depuis un export précédent." | "Imports configuration from a previous export." | "Importiert Konfiguration aus einem früheren Export." |
| `actions.importData.button` | "Importer" | "Import" | "Importieren" |

---

### 2.3 Zotero Import Section (ZoteroImport)

**File:** `src/renderer/src/components/Bibliography/ZoteroImport.tsx`

| Key | FR | EN | DE |
|-----|----|----|-----|
| `zotero.import.title` | "Import depuis Zotero" | "Import from Zotero" | "Aus Zotero importieren" |
| `zotero.import.notConfigured` | "Zotero n'est pas configuré" | "Zotero is not configured" | "Zotero ist nicht konfiguriert" |
| `zotero.import.configureFirst` | "Veuillez d'abord configurer votre connexion Zotero dans les paramètres." | "Please configure your Zotero connection in settings first." | "Bitte konfigurieren Sie zuerst Ihre Zotero-Verbindung in den Einstellungen." |
| `zotero.import.goToSettings` | "Aller aux paramètres" | "Go to Settings" | "Zu den Einstellungen" |
| `zotero.import.loading` | "Chargement des collections Zotero..." | "Loading Zotero collections..." | "Lade Zotero-Sammlungen..." |
| `zotero.import.loadError` | "Erreur lors du chargement des collections Zotero" | "Error loading Zotero collections" | "Fehler beim Laden der Zotero-Sammlungen" |
| `zotero.import.selectCollection` | "Sélectionner une collection" | "Select a collection" | "Sammlung auswählen" |
| `zotero.import.selectPlaceholder` | "Choisir une collection..." | "Choose a collection..." | "Sammlung wählen..." |
| `zotero.import.options` | "Options d'import" | "Import Options" | "Importoptionen" |
| `zotero.import.downloadPDFs` | "Télécharger les PDFs attachés" | "Download attached PDFs" | "Angehängte PDFs herunterladen" |
| `zotero.import.indexPDFs` | "Indexer automatiquement les PDFs" | "Automatically index PDFs" | "PDFs automatisch indizieren" |
| `zotero.import.mergeBibliography` | "Fusionner avec la bibliographie existante" | "Merge with existing bibliography" | "Mit vorhandener Bibliografie zusammenführen" |
| `zotero.import.startImport` | "Démarrer l'import" | "Start Import" | "Import starten" |
| `zotero.import.importing` | "Import en cours..." | "Importing..." | "Wird importiert..." |
| `zotero.import.fetchingMetadata` | "Récupération des métadonnées ({{current}}/{{total}})" | "Fetching metadata ({{current}}/{{total}})" | "Abrufen von Metadaten ({{current}}/{{total}})" |
| `zotero.import.downloadingPDFs` | "Téléchargement des PDFs ({{current}}/{{total}})" | "Downloading PDFs ({{current}}/{{total}})" | "Herunterladen von PDFs ({{current}}/{{total}})" |
| `zotero.import.indexingPDFs` | "Indexation des PDFs ({{current}}/{{total}})" | "Indexing PDFs ({{current}}/{{total}})" | "Indizieren von PDFs ({{current}}/{{total}})" |
| `zotero.import.successTitle` | "Import réussi!" | "Import successful!" | "Import erfolgreich!" |
| `zotero.import.successMessage` | "**{{items}} références** importées\n**{{pdfs}} PDFs** téléchargés\n**{{indexed}} documents** indexés" | "**{{items}} references** imported\n**{{pdfs}} PDFs** downloaded\n**{{indexed}} documents** indexed" | "**{{items}} Referenzen** importiert\n**{{pdfs}} PDFs** heruntergeladen\n**{{indexed}} Dokumente** indiziert" |
| `zotero.import.errorTitle` | "Erreur lors de l'import" | "Import error" | "Importfehler" |
| `zotero.import.close` | "Fermer" | "Close" | "Schließen" |

---

### 2.4 Chat Interface Section (ChatInterface)

**File:** `src/renderer/src/components/Chat/ChatInterface.tsx`

| Key | FR | EN | DE |
|-----|----|----|-----|
| `chat.aiAssistant` | "Assistant IA" | "AI Assistant" | "KI-Assistent" |
| `chat.helpText` | "L'assistant utilise RAG (Retrieval-Augmented Generation) pour répondre à vos questions en se basant sur les documents PDF indexés." | "The assistant uses RAG (Retrieval-Augmented Generation) to answer your questions based on indexed PDF documents." | "Der Assistent verwendet RAG (Retrieval-Augmented Generation), um Ihre Fragen basierend auf indizierten PDF-Dokumenten zu beantworten." |
| `chat.emptyState.title` | "Aucun document indexé" | "No indexed documents" | "Keine indizierten Dokumente" |
| `chat.emptyState.message` | "L'assistant recherchera dans vos PDFs indexés pour répondre à vos questions.\n\nIndexez des PDFs pour commencer." | "The assistant will search through your indexed PDFs to answer your questions.\n\nIndex PDFs to get started." | "Der Assistent durchsucht Ihre indizierten PDFs, um Ihre Fragen zu beantworten.\n\nIndizieren Sie PDFs, um zu beginnen." |

---

### 2.5 Editor Config Section (EditorConfigSection)

**File:** `src/renderer/src/components/Config/EditorConfigSection.tsx`

The following keys already exist in common.json, but help texts are not all used. Verify and complete if necessary.

Already present:
- `editor.fontSizeHelp`
- `editor.currentSize`
- `editor.appliesToEditor`
- `editor.wordWrapHelp`
- `editor.minimapHelp`
- `editor.fontFamilyHelp`
- `editor.fontSystem`
- `editor.fontNote`

---

### 2.6 Citation Card Section (CitationCard)

**File:** `src/renderer/src/components/Bibliography/CitationCard.tsx`

| Key | FR | EN | DE |
|-----|----|----|-----|
| `bibliography.pdfIndexed` | "PDF indexé:" | "PDF indexed:" | "PDF indiziert:" |
| `bibliography.indexError` | "Erreur:" | "Error:" | "Fehler:" |
| `bibliography.viewDetails` | "Voir détails" | "View details" | "Details anzeigen" |
| `bibliography.copyKey` | "Copier la clé" | "Copy key" | "Schlüssel kopieren" |
| `bibliography.indexPDF` | "Indexer le PDF" | "Index PDF" | "PDF indizieren" |
| `bibliography.openPDF` | "Ouvrir le PDF" | "Open PDF" | "PDF öffnen" |
| `bibliography.keyCopied` | "Clé copiée!" | "Key copied!" | "Schlüssel kopiert!" |

---

## 3. Component Modifications

### 3.1 LanguageConfigSection.tsx

**Lines to modify:** 24-26, 42-44

**Before:**
```typescript
const languageLabels = {
  fr: currentLang === 'fr' ? 'Choisir la langue...' :
      currentLang === 'en' ? 'Choose the interface...' : 'Wählen Sie...',
  // ...
};
```

**After:**
```typescript
const languageLabels = {
  fr: t('settings.languageSelector.fr'),
  en: t('settings.languageSelector.en'),
  de: t('settings.languageSelector.de')
};
```

**And replace:**
```typescript
<p className="language-note">
  {currentLang === 'fr'
    ? 'La langue sera appliquée au prochain redémarrage de l\'application.'
    : currentLang === 'en'
      ? 'Language will be applied on next application restart.'
      : 'Die Sprache wird beim nächsten Neustart der Anwendung angewendet.'}
</p>
```

**With:**
```typescript
<p className="language-note">
  {t('settings.languageSelector.changeWarning')}
</p>
```

---

### 3.2 ActionsSection.tsx

**Required actions:**
1. Add `const { t } = useTranslation('common');` at component top
2. Replace all hardcoded texts with `t()` calls

**Replacement examples:**

Line 28-37:
```typescript
// Before
const userConfirmation = prompt(
  ` ATTENTION - Action irréversible\n\n` +
  `Cette action va :\n\n` +
  `• Supprimer TOUS les embeddings vectoriels\n` +
  // ...
);

// After
const userConfirmation = prompt(t('actions.purgeDatabase.confirmMessage'));
```

---

### 3.3 ZoteroImport.tsx

**Required actions:**
1. Add `const { t } = useTranslation('common');` at component top
2. Replace all `alert()` and hardcoded texts

**Examples:**

Line 47:
```typescript
// Before
alert("Zotero n'est pas configuré...");

// After
alert(t('zotero.import.notConfigured') + '\n' + t('zotero.import.configureFirst'));
```

Line 129:
```typescript
// Before
setResultMessage(
  ` Import réussi!\n\n` +
  `**${imported.items} références** importées\n` +
  // ...
);

// After
setResultMessage(
  t('zotero.import.successTitle') + '\n\n' +
  t('zotero.import.successMessage', {
    items: imported.items,
    pdfs: imported.pdfs,
    indexed: imported.indexed
  })
);
```

---

### 3.4 ChatInterface.tsx

**Required actions:**
1. Component already uses `useTranslation`
2. Replace hardcoded texts lines 56, 58, 78-79

**Examples:**

Line 56:
```typescript
// Before
<h2>Assistant IA</h2>

// After
<h2>{t('chat.aiAssistant')}</h2>
```

Line 58:
```typescript
// Before
<p className="chat-help">
  L'assistant utilise RAG (Retrieval-Augmented Generation) pour...
</p>

// After
<p className="chat-help">
  {t('chat.helpText')}
</p>
```

---

### 3.5 CitationCard.tsx

**Required actions:**
1. Add `import { useTranslation } from 'react-i18next';`
2. Add `const { t } = useTranslation('common');`
3. Replace button texts and alerts

---

## 4. Translation Files to Modify

### 4.1 Final File Structure

Each file (`fr/common.json`, `en/common.json`, `de/common.json`) should contain:

```json
{
  "app": { ... },
  "actions": {
    // Existing keys +
    // New keys (ActionsSection)
  },
  "settings": {
    // Existing keys +
    "languageSelector": {
      "label": "...",
      "changeWarning": "...",
      "fr": "...",
      "en": "...",
      "de": "..."
    }
  },
  "editor": { ... }, // Already complete
  "ui": { ... }, // Already complete
  "bibliography": {
    // Existing keys +
    "pdfIndexed": "...",
    "indexError": "...",
    // etc.
  },
  "project": { ... },
  "export": { ... },
  "rag": { ... },
  "llm": { ... },
  "zotero": {
    // Existing keys +
    "import": {
      "title": "...",
      "notConfigured": "...",
      // etc.
    }
  },
  "suggestions": { ... },
  "chat": {
    // Existing keys +
    "aiAssistant": "...",
    "helpText": "...",
    "emptyState": {
      "title": "...",
      "message": "..."
    }
  },
  "corpus": { ... },
  "toolbar": { ... }
}
```

---

## 5. Execution Plan

### Phase 1: Adding Translation Keys
1. Update `public/locales/fr/common.json`
2. Update `public/locales/en/common.json`
3. Update `public/locales/de/common.json`

### Phase 2: Component Modifications
1. `LanguageConfigSection.tsx`
2. `ActionsSection.tsx`
3. `ZoteroImport.tsx`
4. `ChatInterface.tsx`
5. `CitationCard.tsx`

### Phase 3: Testing
1. Test language switching (FR → EN → DE)
2. Verify all modified components
3. Verify no hardcoded text remains

---

## 6. Components to Verify After Migration

### Already Translated Components (verify)
- [x] `ConfigPanel.tsx`
- [x] `SettingsModal.tsx`
- [x] `EditorConfigSection.tsx`
- [x] `UIConfigSection.tsx`
- [x] `BibliographyPanel.tsx`
- [x] `ProjectPanel.tsx`
- [x] `EditorPanel.tsx`
- [x] `MessageInput.tsx`
- [x] `MessageBubble.tsx`
- [x] `SourceCard.tsx`

### New Components to Translate
- [ ] `LanguageConfigSection.tsx`
- [ ] `ActionsSection.tsx`
- [ ] `ZoteroImport.tsx`
- [ ] `ChatInterface.tsx`
- [ ] `CitationCard.tsx`

---

## 7. Validation Checklist

- [ ] All hardcoded texts replaced with `t()`
- [ ] All 3 translation files (fr, en, de) have same keys
- [ ] Language switching works without restart
- [ ] Variable interpolations work (e.g., `{{size}}`, `{{items}}`)
- [ ] Multiline texts handled correctly
- [ ] Confirmations and alerts translated
- [ ] No i18next missing key console warnings

---

## 8. Technical Notes

### Variable Interpolation
```typescript
// FR
"success": "Base optimisée. Gain: {{saved}}"

// Usage
t('actions.optimizeDatabase.success', { saved: '10 MB' })
```

### Multiline Texts
```typescript
// In JSON
"message": "Line 1\n\nLine 2\nLine 3"

// Or use concat
t('zotero.import.successTitle') + '\n\n' + t('zotero.import.successMessage')
```

### Pluralization (future improvement)
i18next natively supports pluralization:
```json
"items": "{{count}} reference",
"items_plural": "{{count}} references"
```

---

**Status:** Migration in progress
**Last updated:** 2026-01-11