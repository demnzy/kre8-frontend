<script lang="ts">
  import { onMount } from 'svelte';
  import { appState } from '../../stores/appState.svelte';
  import { api } from '../../api/client';
  import type { Script, ScriptClip, ScriptVersion, ContentItem, CreatorWatchlist } from '../../types';
  import {
    FileCode,
    Sparkles,
    Copy,
    Check,
    Plus,
    Trash2,
    Clock,
    Wand2,
    Layers,
    Save,
    Film,
    Bot,
    Send,
    History,
    Settings,
    Video,
    FolderOpen,
    Users,
    Zap,
    Play,
    Volume2,
    Mic
  } from 'lucide-svelte';
  import { reveal } from '../../utils/reveal';
  import LoadError from '../layout/LoadError.svelte';
  import ScriptTeleprompterModal from './ScriptTeleprompterModal.svelte';
  import ScriptVoiceoverModal from './ScriptVoiceoverModal.svelte';

  let scripts = $state<Script[]>([]);
  let contentItems = $state<ContentItem[]>([]);
  let activeScript = $state<Script | null>(null);
  let isGenerating = $state(false);
  let isBreakingDown = $state(false);
  let isSavingScript = $state(false);
  let isCopied = $state(false);
  let loadError = $state<string | null>(null);
  let generationError = $state<string | null>(null);
  let pendingCustomInstructions = $state<string | undefined>(undefined);
  let showTeleprompter = $state(false);
  let teleprompterInitialSceneIndex = $state(0);
  let showVoiceoverModal = $state(false);

  // Script Revision Co-Pilot state
  let isRevising = $state(false);
  let revisionInput = $state('');
  let revisionLog = $state<{
    role: 'user' | 'assistant';
    text: string;
    summary?: string[];
    timestamp: string;
  }[]>([]);
  let activeVersionNumber = $state<number | null>(null);

  const REVISION_CHIPS = [
    { label: 'Expand to 60s', prompt: 'Expand this script to a full 60-second runtime (~150 spoken words) with concrete examples and a mid-video re-hook.' },
    { label: 'Expand to 90s', prompt: 'Expand this script to a rich 90-second runtime (~225 spoken words) with deeper proof, a twist, and smooth scene transitions.' },
    { label: 'Expand to 2 min', prompt: 'Expand this script to a full 2-minute runtime (~300 spoken words) with structured beats, real trade-offs, and pattern interrupts.' },
    { label: 'Sharpen Angle', prompt: 'Rewrite with a sharper, less obvious angle—cut generic advice and add specific proof or contrast.' },
    { label: 'Stronger Hook', prompt: 'Rewrite the opening hook to start inside the tension immediately with zero generic intro filler.' },
    { label: 'More Conversational', prompt: 'Make the dialogue sound natural, direct, and spoken like a real conversation.' },
    { label: 'Stronger CTA', prompt: 'Strengthen the closing call to action so it feels natural and drives comments.' }
  ];

  const DURATION_PRESETS = [
    { value: 45, label: '45s (~110w)' },
    { value: 60, label: '60s (~150w)' },
    { value: 90, label: '90s (~225w)' },
    { value: 120, label: '2 min (~300w)' },
    { value: 180, label: '3 min (~450w)' },
    { value: 300, label: '5 min (~750w)' },
    { value: 480, label: '8 min (~1.2k w)' },
    { value: 600, label: '10 min (~1.5k w)' }
  ];

  const ANGLE_OPTIONS = [
    { value: 'auto', label: 'Auto (Smartest)' },
    { value: 'contrarian', label: 'Contrarian / Myth-Buster' },
    { value: 'deep_dive', label: 'Hidden Mechanism' },
    { value: 'case_study', label: 'Real Case Study' },
    { value: 'story', label: 'Story & Stakes' },
    { value: 'playbook', label: 'Step-by-Step Playbook' },
    { value: 'future_shift', label: 'What Happens Next' }
  ];

  function formatDurationLabel(sec?: number): string {
    const s = sec || 60;
    if (s < 60) return `${s}s`;
    const mins = Math.floor(s / 60);
    const rem = s % 60;
    return rem ? `${mins}m ${rem}s` : `${mins}m`;
  }

  let activeProviderName = $derived.by(() => {
    const p = appState.preferences.ai_provider || 'gemini';
    if (p === 'gemini') return 'Google Gemini';
    if (p === 'openai') return 'OpenAI';
    if (p === 'anthropic') return 'Anthropic Claude';
    if (p === 'groq') return 'Groq (Llama 3.3)';
    if (p === 'openrouter') return 'OpenRouter';
    if (p === 'deepseek') return 'DeepSeek';
    return p;
  });

  let hasCustomApiKey = $derived.by(() => {
    const p = appState.preferences.ai_provider || 'gemini';
    if (p === 'gemini') return !!appState.preferences.gemini_api_key;
    if (p === 'openai') return !!appState.preferences.openai_api_key;
    if (p === 'anthropic') return !!appState.preferences.anthropic_api_key;
    if (p === 'groq') return !!appState.preferences.groq_api_key;
    if (p === 'openrouter') return !!appState.preferences.openrouter_api_key;
    if (p === 'deepseek') return !!appState.preferences.deepseek_api_key;
    return false;
  });

  let promptTopic = $state('');
  let promptTone = $state('Conversational & Punchy');
  let promptFormat = $state('Short Video');
  let promptDuration = $state(appState.preferences.default_script_duration || 60);
  let customDurationMode = $state(false);
  let promptAngle = $state('auto');
  let lastChosenAngle = $state<string | null>(null);

  // Quick Creator Context / Seed Info Panel
  let showSeedPanel = $state(false);
  let isSavingSeed = $state(false);
  let seedBioInput = $state('');
  let seedAnglesInput = $state('');
  let seedInfoInput = $state('');

  let watchlistCreators = $state<CreatorWatchlist[]>([]);
  let selectedCreatorId = $state<number | null>(null);
  let activeCreator = $derived(
    selectedCreatorId ? (watchlistCreators.find(c => c.id === selectedCreatorId) || null) : null
  );

  let hasActiveSeedContext = $derived.by(() => {
    if (activeCreator) {
      return !!(
        (activeCreator.seed_info && activeCreator.seed_info.trim()) ||
        (activeCreator.seed_angles && activeCreator.seed_angles.length > 0) ||
        (activeCreator.original_angles && activeCreator.original_angles.trim())
      );
    }
    return !!(
      (appState.preferences.creator_bio && appState.preferences.creator_bio.trim()) ||
      (appState.preferences.creator_angles && appState.preferences.creator_angles.trim()) ||
      (appState.preferences.creator_seed_info && appState.preferences.creator_seed_info.trim())
    );
  });

  function openSeedPanel() {
    if (activeCreator) {
      seedBioInput = activeCreator.original_angles || '';
      seedAnglesInput = (activeCreator.seed_angles || []).join('\n');
      seedInfoInput = activeCreator.seed_info || '';
    } else {
      seedBioInput = appState.preferences.creator_bio || '';
      seedAnglesInput = appState.preferences.creator_angles || '';
      seedInfoInput = appState.preferences.creator_seed_info || '';
    }
    showSeedPanel = !showSeedPanel;
  }

  async function handleSaveSeedContext() {
    if (isSavingSeed) return;
    isSavingSeed = true;
    try {
      if (activeCreator) {
        const parsedAngles = seedAnglesInput
          .split('\n')
          .map(a => a.trim())
          .filter(Boolean);
        const updated = await api.updateWatchlist(activeCreator.id, {
          original_angles: seedBioInput.trim() || undefined,
          seed_angles: parsedAngles,
          seed_info: seedInfoInput.trim() || undefined
        });
        watchlistCreators = watchlistCreators.map(c => (c.id === updated.id ? updated : c));
        appState.showToast(`Saved seed context for ${activeCreator.creator_name}`, 'success');
      } else {
        const updated = await api.updatePreferences({
          creator_bio: seedBioInput.trim(),
          creator_angles: seedAnglesInput.trim(),
          creator_seed_info: seedInfoInput.trim()
        });
        appState.preferences = updated;
        appState.showToast('Saved your creator context for script generation', 'success');
      }
      showSeedPanel = false;
    } catch (e: any) {
      appState.showToast(e.message || 'Could not save creator context', 'error');
    } finally {
      isSavingSeed = false;
    }
  }

  onMount(loadScripts);

  $effect(() => {
    if (appState.pendingScriptDraft) {
      const draft = appState.pendingScriptDraft;
      appState.pendingScriptDraft = null;
      handleIncomingDraft(draft);
    }
  });

  async function handleIncomingDraft(draft: {
    topic: string;
    format?: string;
    tone?: string;
    hooks?: string[];
    talking_points?: string[];
    custom_instructions?: string;
    content_item_id?: number;
    autoGenerate?: boolean;
    creator_watchlist_id?: number;
    creator_name?: string;
    creator_handle?: string;
    creator_pacing?: string;
    creator_hooks?: string[];
    creator_style?: Record<string, any>;
  }) {
    promptTopic = draft.topic;
    if (draft.format) promptFormat = draft.format;
    if (draft.tone) promptTone = draft.tone;
    if (draft.creator_watchlist_id) {
      selectedCreatorId = draft.creator_watchlist_id;
    } else if (draft.creator_name && watchlistCreators.length > 0) {
      const match = watchlistCreators.find(c => c.creator_name.toLowerCase() === draft.creator_name!.toLowerCase());
      if (match) selectedCreatorId = match.id;
    }

    const combinedContext = [
      draft.custom_instructions,
      draft.hooks && draft.hooks.length > 0 ? `Viral Hooks:\n${draft.hooks.join('\n')}` : '',
      draft.talking_points && draft.talking_points.length > 0 ? `Talking Points:\n${draft.talking_points.join('\n')}` : ''
    ].filter(Boolean).join('\n\n') || undefined;
    pendingCustomInstructions = combinedContext;

    // Immediately set activeScript to the incoming topic so the user never sees an unrelated fallback
    activeScript = {
      id: 0,
      content_item_id: draft.content_item_id,
      title: draft.topic,
      tone: promptTone,
      target_duration_seconds: promptDuration,
      full_script: draft.autoGenerate
        ? `Drafting script with ${activeProviderName}...\n\nTopic: ${draft.topic}\nNiche: ${appState.preferences.primary_niche}\nFormat: ${promptFormat}\n\nCrafting hooks, dialogue, and camera scenes...`
        : '',
      generated_hooks: draft.hooks && draft.hooks.length > 0 ? draft.hooks : ['Generating high-retention hooks...'],
      generated_ctas: ['Follow for more creator insights!'],
      clips: [
        {
          clip_number: 1,
          spoken_dialogue: draft.hooks?.[0] || 'Hook opening...',
          estimated_duration: 6,
          on_screen_text: 'ATTENTION',
          visual_direction: 'Direct to camera with punch-in zoom',
          transition: 'Zoom In'
        }
      ],
      created_at: new Date().toISOString(),
      updated_at: new Date().toISOString()
    };

    if (draft.autoGenerate) {
      await generateLiveScript(draft.topic, promptTone, promptFormat, promptDuration, combinedContext, draft.content_item_id);
    }
  }

  function seedInitialVersionIfNeeded(script: Script) {
    if (!script.versions || script.versions.length === 0) {
      if (script.full_script) {
        script.versions = [
          {
            version: 1,
            label: 'Initial Draft',
            full_script: script.full_script,
            clips: script.clips ? JSON.parse(JSON.stringify(script.clips)) : [],
            timestamp: script.created_at || new Date().toISOString()
          }
        ];
        activeVersionNumber = 1;
      }
    } else {
      activeVersionNumber = script.versions[script.versions.length - 1].version;
    }
  }

  async function handleReviseScript(customPrompt?: string) {
    const rawInstruction = (customPrompt || revisionInput).trim();
    if (!rawInstruction || !activeScript?.full_script || isRevising) return;
    if (!appState.requireApiKey()) return;

    try {
      isRevising = true;
      const userMsgTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      revisionLog = [
        ...revisionLog,
        { role: 'user', text: rawInstruction, timestamp: userMsgTime }
      ];
      revisionInput = '';

      appState.showToast(`Revising script with ${activeProviderName}...`, 'info');

      const fullInstruction = activeCreator
        ? `[Creator Voice: ${activeCreator.creator_name} | Style: ${activeCreator.pacing_style || 'Punchy & Direct'}]\n${rawInstruction}`
        : rawInstruction;

      const res = await api.reviseScript({
        script_id: activeScript.id || undefined,
        current_script: activeScript.full_script,
        current_clips: activeScript.clips || [],
        instruction: fullInstruction,
        target_duration_seconds: activeScript.target_duration_seconds
      });

      activeScript.full_script = res.revised_script;

      if (res.revised_clips && res.revised_clips.length > 0) {
        activeScript.clips = res.revised_clips;
      }

      if (res.versions && res.versions.length > 0) {
        activeScript.versions = res.versions;
        activeVersionNumber = res.versions[res.versions.length - 1].version;
      } else {
        const nextVer = (activeScript.versions?.length || 0) + 1;
        const newVer: ScriptVersion = {
          version: nextVer,
          label: rawInstruction.length > 24 ? rawInstruction.slice(0, 22) + '...' : rawInstruction,
          full_script: res.revised_script,
          clips: res.revised_clips || activeScript.clips || [],
          timestamp: new Date().toISOString()
        };
        activeScript.versions = [...(activeScript.versions || []), newVer];
        activeVersionNumber = nextVer;
      }

      const aiMsgTime = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      const summaryList = res.summary_of_changes
        ? (Array.isArray(res.summary_of_changes) ? res.summary_of_changes : [res.summary_of_changes])
        : [];
      revisionLog = [
        ...revisionLog,
        {
          role: 'assistant',
          text: res.assistant_message || 'I have updated your script and scene clips.',
          summary: summaryList,
          timestamp: aiMsgTime
        }
      ];

      appState.showToast('Script revised & clips updated!', 'success');
    } catch (e: any) {
      // Restore typed instruction so the creator doesn't have to retype it
      if (!customPrompt && !revisionInput) {
        revisionInput = rawInstruction;
      }
      appState.showToast(e.message || 'Revision failed', 'error');
      revisionLog = [
        ...revisionLog,
        {
          role: 'assistant',
          text: `Revision error: ${e.message}`,
          timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
        }
      ];
    } finally {
      isRevising = false;
    }
  }

  function handleRollbackVersion(ver: ScriptVersion) {
    if (!activeScript) return;
    activeScript.full_script = ver.full_script;
    if (ver.clips && ver.clips.length > 0) {
      activeScript.clips = JSON.parse(JSON.stringify(ver.clips));
    }
    activeVersionNumber = ver.version;
    appState.showToast(`Loaded version v${ver.version} (${ver.label})`, 'info');
  }

  async function generateLiveScript(
    topic: string,
    tone: string,
    format: string,
    duration: number,
    customInstructions?: string,
    contentItemId?: number
  ) {
    if (!appState.requireApiKey()) return;
    try {
      isGenerating = true;
      generationError = null;
      appState.showToast(`${activeProviderName} is generating complete script for "${topic}"...`, 'info');
      const res = await api.generateScript({
        topic: topic,
        niche: appState.preferences.primary_niche,
        tone: tone,
        format: format,
        target_duration_seconds: duration,
        angle_strategy: promptAngle,
        custom_instructions: customInstructions || pendingCustomInstructions,
        creator_watchlist_id: selectedCreatorId || undefined,
        creator_style: activeCreator ? {
          creator_name: activeCreator.creator_name,
          handle: activeCreator.handle,
          platform: activeCreator.platform,
          pacing_style: activeCreator.pacing_style,
          signature_hooks: activeCreator.signature_hooks,
          personal_notes: activeCreator.personal_notes,
          original_angles: activeCreator.original_angles,
          seed_angles: activeCreator.seed_angles,
          seed_info: activeCreator.seed_info
        } : undefined
      });
      lastChosenAngle = res.chosen_angle || null;

      const saved = await api.createScript({
        content_item_id: contentItemId ?? activeScript?.content_item_id,
        title: res.title || topic,
        tone: tone,
        target_duration_seconds: duration,
        full_script: res.full_script,
        generated_hooks: res.hooks || [],
        generated_ctas: res.ctas || [],
        clips: res.clips || []
      });

      seedInitialVersionIfNeeded(saved);
      scripts = [saved, ...scripts.filter(s => s.id !== saved.id)];
      activeScript = saved;
      appState.counts.scripts = scripts.length;
      promptTopic = saved.title || topic;
      promptTone = tone;
      promptFormat = format;
      promptDuration = duration;
      pendingCustomInstructions = undefined;
      appState.showToast(`Script generated: "${saved.title}"!`, 'success');
    } catch (e: any) {
      generationError = e.message || 'Generation failed';
      promptTopic = topic;
      appState.showToast(generationError, 'error');
    } finally {
      isGenerating = false;
    }
  }

  async function loadScripts() {
    loadError = null;
    try {
      const [loadedScripts, loadedContent, loadedWatchlist] = await Promise.all([
        api.getScripts(),
        api.getContentItems().catch(() => [] as ContentItem[]),
        api.getWatchlist().catch(() => [] as CreatorWatchlist[])
      ]);
      scripts = loadedScripts;
      contentItems = loadedContent;
      watchlistCreators = loadedWatchlist;
      appState.counts.scripts = scripts.length;
      if (scripts.length > 0) {
        if (!activeScript || activeScript.id !== 0) {
          activeScript = scripts[0];
          seedInitialVersionIfNeeded(activeScript);
        }
      } else if (!activeScript) {
        activeScript = {
          id: 0,
          title: `Getting Started with ${appState.preferences.primary_niche}`,
          tone: 'Conversational',
          target_duration_seconds: 60,
          full_script: `[HOOK]\nWelcome to Script Studio. Click "New Script" to write a full video script with ${activeProviderName}.\n\n[CORE BREAKDOWN]\nOr select any daily news angle in Discover to automatically draft and generate your video scripts here.\n\n[CALL TO ACTION]\nFollow for more creator insights!`,
          generated_hooks: [
            `Stop scrolling: here is how to master ${appState.preferences.sub_niche || appState.preferences.primary_niche}.`,
            'The exact formula top creators use every day.'
          ],
          generated_ctas: [
            'Follow for more daily breakdowns in this space.'
          ],
          clips: [
            {
              clip_number: 1,
              spoken_dialogue: `Stop scrolling: here is how to master ${appState.preferences.primary_niche}.`,
              estimated_duration: 6,
              on_screen_text: 'STOP SCROLLING',
              visual_direction: 'Direct to camera with punch-in zoom',
              transition: 'Zoom In'
            }
          ],
          created_at: new Date().toISOString(),
          updated_at: new Date().toISOString()
        };
        seedInitialVersionIfNeeded(activeScript);
      }
    } catch (e: any) {
      loadError = e?.message || "Couldn't load your saved scripts.";
    }
  }

  function selectSavedScript(script: Script) {
    activeScript = script;
    promptTopic = script.title || '';
    if (script.tone) promptTone = script.tone;
    if (script.target_duration_seconds) promptDuration = script.target_duration_seconds;
    revisionLog = [];
    seedInitialVersionIfNeeded(activeScript);
  }

  function handleStartBlankScript() {
    activeScript = {
      id: 0,
      title: 'Untitled Script',
      tone: 'Conversational',
      target_duration_seconds: 60,
      full_script: '[HOOK]\n\n[MAIN POINTS]\n\n[CTA]\n',
      generated_hooks: [],
      generated_ctas: [],
      clips: [],
      versions: [],
      created_at: new Date().toISOString(),
      updated_at: new Date().toISOString()
    };
    promptTopic = '';
    promptTone = 'Conversational & Punchy';
    promptDuration = 60;
    selectedCreatorId = null;
    revisionLog = [];
    activeVersionNumber = null;
  }

  async function handleDeleteScript(id: number) {
    if (!id) return;
    try {
      await api.deleteScript(id);
      scripts = scripts.filter(s => s.id !== id);
      appState.counts.scripts = scripts.length;
      if (activeScript?.id === id) {
        activeScript = scripts[0] || null;
        if (!activeScript) handleStartBlankScript();
      }
      appState.showToast('Script deleted', 'info');
    } catch (e: any) {
      appState.showToast(e.message || 'Could not delete script', 'error');
    }
  }

  async function handleSendToPipeline() {
    if (!activeScript) return;
    try {
      const created = await api.createContentItem({
        title: activeScript.title || 'New Video Script',
        description: (activeScript.full_script || '').slice(0, 240),
        platform: 'YouTube',
        format: 'Short/Reel',
        category: appState.preferences.primary_niche,
        status: 'Ready to Record',
        priority: 'High'
      });
      contentItems = [created, ...contentItems];
      activeScript.content_item_id = created.id;
      if (activeScript.id) {
        const updated = await api.updateScript(activeScript.id, activeScript);
        activeScript = updated;
        scripts = scripts.map(s => (s.id === updated.id ? updated : s));
      }
      appState.showToast(`Added "${created.title}" to Content Pipeline (Ready to Record)`, 'success');
    } catch (e: any) {
      appState.showToast(e.message || 'Could not add to pipeline', 'error');
    }
  }

  function insertTextSnippet(snippet: string, position: 'start' | 'end') {
    if (!activeScript) return;
    const current = activeScript.full_script || '';
    activeScript.full_script =
      position === 'start'
        ? `[HOOK]\n${snippet}\n\n${current}`.trim()
        : `${current}\n\n[CTA]\n${snippet}`.trim();
    appState.showToast(position === 'start' ? 'Hook inserted at start of script' : 'CTA appended to script', 'info');
  }

  let wordCount = $derived(
    activeScript?.full_script ? activeScript.full_script.trim().split(/\s+/).length : 0
  );
  let estimatedDurationSec = $derived(Math.round(wordCount / 2.5));
  let clipsDurationTotal = $derived(
    activeScript?.clips ? activeScript.clips.reduce((sum, c) => sum + (c.estimated_duration || 0), 0) : 0
  );

  async function handleBreakdownClips() {
    if (!activeScript?.full_script) return;
    if (!appState.requireApiKey()) return;
    try {
      isBreakingDown = true;
      appState.showToast('Breaking script into scene cards...', 'info');
      const res = await api.breakdownClips(activeScript.full_script, activeScript.target_duration_seconds);
      if (activeScript) {
        activeScript.clips = res.clips;
      }
      appState.showToast('Parsed script into independent scenes!', 'success');
    } catch (e: any) {
      appState.showToast(e.message || 'Breakdown failed', 'error');
    } finally {
      isBreakingDown = false;
    }
  }

  async function handleSaveScript() {
    if (!activeScript || isSavingScript) return;
    isSavingScript = true;
    try {
      if (activeScript.id) {
        const updated = await api.updateScript(activeScript.id, activeScript);
        activeScript = updated;
        scripts = scripts.map(s => (s.id === updated.id ? updated : s));
      } else {
        const created = await api.createScript(activeScript);
        activeScript = created;
        scripts = [created, ...scripts];
        appState.counts.scripts = scripts.length;
      }
      appState.showToast('Script and clips saved!', 'success');
    } catch (e: any) {
      appState.showToast(e.message || 'Save failed', 'error');
    } finally {
      isSavingScript = false;
    }
  }

  function handleAddClip() {
    if (!activeScript) return;
    const nextNum = (activeScript.clips?.length || 0) + 1;
    const newClip: ScriptClip = {
      clip_number: nextNum,
      spoken_dialogue: '',
      estimated_duration: 5,
      on_screen_text: `SCENE ${nextNum}`,
      visual_direction: 'Camera framing notes...',
      transition: 'Cut'
    };
    activeScript.clips = [...(activeScript.clips || []), newClip];
  }

  function handleRemoveClip(index: number) {
    if (!activeScript?.clips) return;
    activeScript.clips = activeScript.clips.filter((_, i) => i !== index);
    activeScript.clips.forEach((c, idx) => (c.clip_number = idx + 1));
  }

  function copyTeleprompterText() {
    if (!activeScript?.full_script) return;
    navigator.clipboard.writeText(activeScript.full_script);
    isCopied = true;
    appState.showToast('Copied to clipboard for teleprompter!', 'info');
    setTimeout(() => (isCopied = false), 2500);
  }
</script>

<div class="space-y-6 animate-in fade-in duration-300">
  <!-- Swiss Header -->
  <div class="swiss-card p-6 border border-purple-900/60 bg-[#10071c] space-y-4">
    <div class="flex items-center justify-between border-b border-purple-900/40 pb-3">
      <div class="flex items-center gap-2">
        <FileCode class="w-4 h-4 text-amber-400" />
        <span class="swiss-tag text-amber-400">
          Script Drafting & Scenes
        </span>
      </div>
      <span class="swiss-tag text-purple-400 font-mono">
        AI Assisted
      </span>
    </div>

    <!-- Top Row: Title & Utility Actions -->
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-white font-display">
          Script Studio
        </h1>
        <p class="text-xs text-slate-300 mt-1">
          Draft spoken scripts, test 3-second hook formulas, and structure scenes for filming.
        </p>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button
          onclick={() => (showVoiceoverModal = true)}
          disabled={!activeScript || (!activeScript.full_script && (!activeScript.clips || activeScript.clips.length === 0))}
          class="flex items-center gap-1.5 px-3 py-1.5 bg-black border border-purple-900 hover:border-amber-400 text-amber-300 text-xs font-mono transition-all disabled:opacity-50"
          title="Synthesize and manage spoken voiceover audio"
        >
          <Volume2 class="w-3.5 h-3.5 text-amber-400" />
          <span>Voiceover</span>
          {#if activeScript?.full_audio_url || activeScript?.clips?.some(c => c.audio_url)}
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
          {/if}
        </button>

        <button
          onclick={() => {
            teleprompterInitialSceneIndex = 0;
            showTeleprompter = true;
          }}
          disabled={!activeScript || (!activeScript.full_script && (!activeScript.clips || activeScript.clips.length === 0))}
          class="flex items-center gap-1.5 px-3.5 py-1.5 bg-amber-400 hover:bg-amber-300 text-black text-xs font-bold font-display tracking-wider transition-all disabled:opacity-50 shadow-sm"
          title="Open teleprompter playmode with synchronized word highlighting & scene pacing"
        >
          <Play class="w-3.5 h-3.5 fill-black text-black" />
          <span>Play Mode</span>
        </button>

        <button
          onclick={copyTeleprompterText}
          class="flex items-center gap-1.5 px-3 py-1.5 bg-black border border-purple-900 hover:border-amber-400/50 text-slate-200 text-xs font-mono transition-all"
          title="Copy script text to clipboard"
        >
          {#if isCopied}
            <Check class="w-3.5 h-3.5 text-emerald-400" />
            <span>Copied</span>
          {:else}
            <Copy class="w-3.5 h-3.5 text-amber-400" />
            <span>Copy Text</span>
          {/if}
        </button>

        <button
          onclick={handleSaveScript}
          disabled={isSavingScript}
          class="flex items-center gap-1.5 px-3.5 py-1.5 bg-purple-950/80 hover:bg-purple-900 text-amber-300 border border-purple-800 text-xs font-mono font-bold tracking-wider transition-all disabled:opacity-50"
        >
          <Save class="w-3.5 h-3.5" />
          <span>{isSavingScript ? 'Saving...' : 'Save Draft'}</span>
        </button>
      </div>
    </div>

    <!-- Generation Control Bar (Dedicated Line) -->
    <div class="pt-3 border-t border-purple-900/40 flex flex-wrap items-center justify-between gap-3">
      <div class="flex flex-wrap items-center gap-2">
        <!-- Video Type Dropdown -->
        <div class="flex items-center gap-1.5 px-2.5 py-1.5 bg-black border border-purple-900/60 text-xs font-mono">
          <Film class="w-3.5 h-3.5 text-amber-400 shrink-0" />
          <span class="text-slate-400 shrink-0">Type:</span>
          <select
            bind:value={promptFormat}
            onchange={(e) => {
              const val = e.currentTarget.value;
              promptFormat = val;
              if (val === 'Short Video') promptDuration = Math.max(promptDuration, 60);
              else if (val === 'YouTube Long') promptDuration = 300;
              else if (val === 'LinkedIn Post') promptDuration = 120;
              customDurationMode = !DURATION_PRESETS.some(p => p.value === promptDuration);
              if (activeScript) activeScript.target_duration_seconds = promptDuration;
            }}
            class="bg-transparent text-amber-300 font-mono text-xs focus:outline-none cursor-pointer max-w-[130px] truncate"
          >
            <option value="Short Video" class="bg-[#10071c] text-amber-300">Short Video</option>
            <option value="YouTube Long" class="bg-[#10071c] text-amber-300">YouTube Long</option>
            <option value="LinkedIn Post" class="bg-[#10071c] text-amber-300">LinkedIn Video</option>
          </select>
        </div>

        <!-- Script Length Picker -->
        <div class="flex items-center gap-1.5 px-2.5 py-1.5 bg-black border border-purple-900/60 text-xs font-mono">
          <Clock class="w-3.5 h-3.5 text-amber-400 shrink-0" />
          <span class="text-slate-400 shrink-0">Length:</span>
          {#if customDurationMode}
            <input
              type="number"
              min={35}
              max={1800}
              step={15}
              bind:value={promptDuration}
              onchange={() => {
                if (promptDuration < 35) promptDuration = 45;
                if (activeScript) activeScript.target_duration_seconds = promptDuration;
              }}
              class="w-16 bg-purple-950/60 border border-purple-800 px-1.5 py-0.5 text-amber-300 text-xs font-mono focus:outline-none focus:border-amber-400"
            />
            <span class="text-slate-400 text-[11px]">sec</span>
            <button
              type="button"
              onclick={() => {
                customDurationMode = false;
                if (!DURATION_PRESETS.some(p => p.value === promptDuration)) {
                  promptDuration = 90;
                  if (activeScript) activeScript.target_duration_seconds = 90;
                }
              }}
              class="text-[10px] text-slate-400 hover:text-amber-300 ml-0.5"
              title="Back to presets"
            >
              Presets
            </button>
          {:else}
            <select
              value={DURATION_PRESETS.some(p => p.value === promptDuration) ? String(promptDuration) : 'custom'}
              onchange={(e) => {
                const val = e.currentTarget.value;
                if (val === 'custom') {
                  customDurationMode = true;
                } else {
                  promptDuration = Number(val);
                  if (activeScript) activeScript.target_duration_seconds = promptDuration;
                }
              }}
              class="bg-transparent text-amber-300 font-mono text-xs focus:outline-none cursor-pointer"
            >
              {#each DURATION_PRESETS as preset}
                <option value={String(preset.value)} class="bg-[#10071c] text-amber-300">{preset.label}</option>
              {/each}
              <option value="custom" class="bg-[#10071c] text-purple-300">Custom length...</option>
            </select>
          {/if}
        </div>

        <!-- Smart Angle Lens Picker -->
        <div class="flex items-center gap-1.5 px-2.5 py-1.5 bg-black border border-purple-900/60 text-xs font-mono">
          <Zap class="w-3.5 h-3.5 text-amber-400 shrink-0" />
          <span class="text-slate-400 shrink-0">Angle:</span>
          <select
            bind:value={promptAngle}
            class="bg-transparent text-amber-300 font-mono text-xs focus:outline-none cursor-pointer max-w-[155px] truncate"
          >
            {#each ANGLE_OPTIONS as opt}
              <option value={opt.value} class="bg-[#10071c] text-amber-300">{opt.label}</option>
            {/each}
          </select>
        </div>

        {#if watchlistCreators.length > 0}
          <div class="flex items-center gap-1.5 px-2.5 py-1.5 bg-black border border-purple-900/60 text-xs font-mono">
            <Users class="w-3.5 h-3.5 text-amber-400 shrink-0" />
            <span class="text-slate-400 shrink-0">Voice:</span>
            <select
              value={selectedCreatorId ?? ''}
              onchange={(e) => {
                const val = e.currentTarget.value;
                selectedCreatorId = val ? Number(val) : null;
                showSeedPanel = false;
              }}
              class="bg-transparent text-amber-300 font-mono text-xs focus:outline-none cursor-pointer max-w-[140px] sm:max-w-[180px] truncate"
            >
              <option value="" class="bg-[#10071c] text-slate-300">Your Voice</option>
              {#each watchlistCreators as creator}
                <option value={creator.id} class="bg-[#10071c] text-amber-300">
                  {creator.creator_name} ({creator.handle})
                </option>
              {/each}
            </select>
          </div>
        {/if}

        <!-- Quick Creator Seed Context Toggle -->
        <button
          type="button"
          onclick={openSeedPanel}
          class="flex items-center gap-1.5 px-2.5 py-1.5 border text-xs font-mono transition-colors {showSeedPanel
            ? 'bg-amber-400/15 border-amber-400 text-amber-300'
            : hasActiveSeedContext
              ? 'bg-emerald-950/30 border-emerald-700/60 text-emerald-300 hover:border-amber-400/60'
              : 'bg-black border-purple-900/60 text-slate-300 hover:border-amber-400/60'}"
          title="Edit creator angles and reference info used by AI script generation"
        >
          <span class="w-1.5 h-1.5 rounded-full {hasActiveSeedContext ? 'bg-emerald-400' : 'bg-slate-500'}"></span>
          <span>{activeCreator ? `${activeCreator.creator_name} Seed` : 'Creator Seed'}</span>
        </button>
      </div>

      <button
        onclick={() => {
          const topic = activeScript?.title || promptTopic || 'New Video Script';
          generateLiveScript(
            topic,
            promptTone,
            promptFormat,
            promptDuration,
            pendingCustomInstructions,
            activeScript?.content_item_id
          );
        }}
        disabled={isGenerating}
        class="flex items-center gap-2 px-5 py-2 bg-amber-400 hover:bg-amber-300 text-black text-xs font-bold font-display tracking-wider transition-all disabled:opacity-50 shadow-md shrink-0"
      >
        <Sparkles class="w-4 h-4 text-black shrink-0 {isGenerating ? 'animate-spin' : ''}" />
        <span>{isGenerating ? 'Generating...' : `Generate Script (${formatDurationLabel(promptDuration)})`}</span>
      </button>
    </div>

    <!-- Inline Creator Angle & Info Seeding Panel -->
    {#if showSeedPanel}
      <div class="p-4 bg-black/80 border border-amber-400/40 space-y-3">
        <div class="flex items-center justify-between border-b border-purple-900/40 pb-2">
          <div>
            <h3 class="text-xs font-bold text-white font-display">
              {activeCreator ? `Seed Angles & Info for ${activeCreator.creator_name}` : 'Your Creator Seed Context'}
            </h3>
            <p class="text-[11px] text-slate-400 font-mono">
              {activeCreator
                ? 'Saved to this creator profile and automatically injected whenever you generate scripts in their voice.'
                : 'Saved to your profile and automatically used in every script you generate.'}
            </p>
          </div>
          <button
            type="button"
            onclick={() => (showSeedPanel = false)}
            class="text-xs font-mono text-slate-400 hover:text-white px-2 py-1"
          >
            Close
          </button>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
          <div>
            <label for="studio-seed-bio" class="block text-[10px] font-mono text-slate-400 mb-1">
              {activeCreator ? 'Emulation Notes' : 'About You & Background'}
            </label>
            <textarea
              id="studio-seed-bio"
              bind:value={seedBioInput}
              rows={3}
              placeholder={activeCreator
                ? 'How to adapt their delivery, pacing, or framing...'
                : 'Who you are, what you build, and your credibility...'}
              class="w-full p-2.5 bg-[#0b0414] border border-purple-900 text-xs text-slate-100 font-mono focus:outline-none focus:border-amber-400"
            ></textarea>
          </div>

          <div>
            <label for="studio-seed-angles" class="block text-[10px] font-mono text-slate-400 mb-1">
              {activeCreator ? 'Seeded Angles (one per line)' : 'Go-To Angles & Beliefs'}
            </label>
            <textarea
              id="studio-seed-angles"
              bind:value={seedAnglesInput}
              rows={3}
              placeholder={activeCreator
                ? 'One reusable angle per line...\nContrarian take on popular tools\nBehind-the-scenes breakdown'
                : 'Your signature takes, contrarian views, or recurring themes...'}
              class="w-full p-2.5 bg-[#0b0414] border border-purple-900 text-xs text-slate-100 font-mono focus:outline-none focus:border-amber-400"
            ></textarea>
          </div>

          <div>
            <label for="studio-seed-info" class="block text-[10px] font-mono text-slate-400 mb-1">
              Reference Info & Facts
            </label>
            <textarea
              id="studio-seed-info"
              bind:value={seedInfoInput}
              rows={3}
              placeholder="Products, stories, audience pain points, vocabulary, or rules the AI should know..."
              class="w-full p-2.5 bg-[#0b0414] border border-purple-900 text-xs text-slate-100 font-mono focus:outline-none focus:border-amber-400"
            ></textarea>
          </div>
        </div>

        <div class="flex items-center justify-end gap-2 pt-1">
          <button
            type="button"
            onclick={() => (showSeedPanel = false)}
            class="px-3 py-1.5 text-xs font-mono text-slate-400 hover:text-white"
          >
            Cancel
          </button>
          <button
            type="button"
            onclick={handleSaveSeedContext}
            disabled={isSavingSeed}
            class="flex items-center gap-1.5 px-4 py-1.5 bg-amber-400 hover:bg-amber-300 text-black text-xs font-bold font-display disabled:opacity-50"
          >
            <Save class="w-3.5 h-3.5" />
            <span>{isSavingSeed ? 'Saving...' : 'Save Context'}</span>
          </button>
        </div>
      </div>
    {/if}

    <!-- Saved Scripts Switcher Bar -->
    {#if scripts.length > 0}
      <div class="pt-3 border-t border-purple-900/40 flex items-center gap-2 overflow-x-auto pb-1">
        <div class="flex items-center gap-1.5 text-xs font-mono text-slate-400 shrink-0 mr-1">
          <FolderOpen class="w-3.5 h-3.5 text-amber-400" />
          <span>Saved Scripts ({scripts.length}):</span>
        </div>
        {#each scripts as s}
          <div class="flex items-center shrink-0 border transition-all {activeScript?.id === s.id
            ? 'bg-amber-400/15 border-amber-400 text-amber-300'
            : 'bg-black/60 border-purple-900/60 text-slate-300 hover:border-purple-700'}">
            <button
              type="button"
              onclick={() => selectSavedScript(s)}
              class="px-3 py-1 text-xs font-mono truncate max-w-[200px]"
            >
              {s.title}
            </button>
            <button
              type="button"
              onclick={() => handleDeleteScript(s.id)}
              title="Delete script"
              class="px-1.5 py-1 text-slate-500 hover:text-rose-400 border-l border-purple-900/40"
            >
              <Trash2 class="w-3 h-3" />
            </button>
          </div>
        {/each}
      </div>
    {/if}
  </div>

  {#if loadError}
    <LoadError message={loadError} onRetry={loadScripts} />
  {/if}
  {#if generationError}
    <LoadError
      message={generationError}
      onRetry={() => generateLiveScript(promptTopic || activeScript?.title || '', promptTone, promptFormat, promptDuration)}
    />
  {/if}

  {#if activeScript}
    <!-- Two Column Workspace -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
      <!-- Left Column: Script Drafting (7 cols) -->
      <div class="lg:col-span-7 space-y-5">
        <div class="swiss-card p-5 border border-purple-900/60 bg-[#10071c] space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-purple-900/40 pb-3">
            <input
              type="text"
              bind:value={activeScript.title}
              placeholder="Script Title..."
              class="text-lg font-bold text-white bg-transparent border-none focus:outline-none w-full font-display tracking-tight"
            />
            <div class="flex items-center gap-2 shrink-0">
              {#if activeCreator}
                <span class="swiss-tag px-2 py-1 bg-purple-950/70 border border-purple-800 text-purple-300 text-[10px] font-mono">
                  Voice: {activeCreator.creator_name}
                </span>
              {/if}
              <span class="swiss-tag px-2 py-1 bg-black border border-purple-900 text-amber-400">
                ~{estimatedDurationSec}s / {formatDurationLabel(activeScript.target_duration_seconds)} [{wordCount} words]
              </span>
            </div>
          </div>

          {#if lastChosenAngle}
            <div class="p-3 bg-purple-950/30 border border-purple-800/50 flex items-start justify-between gap-3 text-xs font-mono">
              <div class="space-y-0.5">
                <span class="text-[10px] text-amber-400 font-bold uppercase tracking-wider">Script Angle</span>
                <p class="text-slate-200 leading-relaxed">{lastChosenAngle}</p>
              </div>
              <button
                type="button"
                onclick={() => (lastChosenAngle = null)}
                class="text-slate-500 hover:text-slate-300 text-xs shrink-0"
                title="Dismiss"
              >
                ✕
              </button>
            </div>
          {/if}

          <!-- Version History Bar -->
          {#if activeScript.versions && activeScript.versions.length > 0}
            <div class="flex items-center gap-2 overflow-x-auto pb-1 pt-0.5 border-b border-purple-900/30">
              <div class="flex items-center gap-1 text-[10px] font-mono text-slate-400 shrink-0">
                <History class="w-3 h-3 text-amber-400" />
                <span>Versions:</span>
              </div>
              <div class="flex items-center gap-1.5 shrink-0">
                {#each activeScript.versions as ver}
                  <button
                    type="button"
                    onclick={() => handleRollbackVersion(ver)}
                    class="px-2 py-0.5 text-[10px] font-mono border transition-all {activeVersionNumber === ver.version ? 'bg-amber-400 text-black border-amber-300 font-bold' : 'bg-black/60 text-slate-300 border-purple-900 hover:border-amber-400/50'}"
                    title={`Restore version ${ver.version}: ${ver.label}`}
                  >
                    v{ver.version} <span class="opacity-70">({ver.label})</span>
                  </button>
                {/each}
              </div>
            </div>
          {/if}

          {#if (!activeScript.full_script || activeScript.full_script.trim().length === 0 || activeScript.full_script.startsWith('[HOOK]\n\n[MAIN POINTS]') || activeScript.full_script.includes('Click "Generate Script') || (!activeScript.clips || activeScript.clips.length === 0)) && activeScript.title}
            <div class="p-4 bg-black/80 border border-amber-400/40 space-y-2.5">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div class="space-y-0.5">
                  <div class="flex items-center gap-2">
                    <Sparkles class="w-4 h-4 text-amber-400 shrink-0" />
                    <span class="text-xs font-bold text-white font-display">Draft Ready to Generate: "{activeScript.title}"</span>
                  </div>
                  <p class="text-[11px] text-slate-300 font-mono">
                    Format: {promptFormat} • Target: ~{promptDuration}s • Persona: {activeCreator ? activeCreator.creator_name : 'Default'}
                  </p>
                </div>

                <button
                  type="button"
                  onclick={() => generateLiveScript(
                    activeScript.title,
                    promptTone,
                    promptFormat,
                    promptDuration,
                    pendingCustomInstructions,
                    activeScript.content_item_id
                  )}
                  disabled={isGenerating}
                  class="flex items-center justify-center gap-2 px-4 py-2 bg-amber-400 hover:bg-amber-300 text-black text-xs font-bold font-display tracking-wider transition-all disabled:opacity-50 shrink-0 shadow-md"
                >
                  <Sparkles class="w-3.5 h-3.5 text-black {isGenerating ? 'animate-spin' : ''}" />
                  <span>{isGenerating ? 'Drafting...' : `Generate Script with ${activeProviderName}`}</span>
                </button>
              </div>
            </div>
          {/if}

          <div>
            <label for="script-editor-content" class="block swiss-tag text-slate-400 mb-1.5">Dialogue & Teleprompter Text</label>
            <textarea
              id="script-editor-content"
              bind:value={activeScript.full_script}
              rows={14}
              placeholder="Write your dialogue here... Use [HOOK], [POINT 1], and [CTA] to organize sections."
              class="w-full p-4 bg-black border border-purple-950 text-slate-100 text-xs font-mono leading-relaxed placeholder-slate-600 focus:outline-none focus:border-amber-400"
            ></textarea>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 pt-2">
            <div class="flex items-center gap-2">
              <select
                value={activeScript.content_item_id ?? ''}
                onchange={(e) => {
                  const v = e.currentTarget.value;
                  if (activeScript) activeScript.content_item_id = v ? Number(v) : undefined;
                }}
                class="px-2.5 py-1.5 bg-black border border-purple-900 text-xs font-mono text-slate-300 focus:outline-none focus:border-amber-400 max-w-[220px] truncate"
              >
                <option value="">Link to pipeline video (optional)</option>
                {#each contentItems as ci}
                  <option value={ci.id}>{ci.title} ({ci.status})</option>
                {/each}
              </select>

              {#if !activeScript.content_item_id}
                <button
                  type="button"
                  onclick={handleSendToPipeline}
                  class="flex items-center gap-1.5 px-2.5 py-1.5 bg-black hover:bg-purple-950 text-amber-300 border border-purple-800 text-xs font-mono transition-colors"
                  title="Create a Ready to Record video in your Content Pipeline from this script"
                >
                  <Video class="w-3.5 h-3.5" />
                  <span>Send to Pipeline</span>
                </button>
              {/if}
            </div>

            <div class="flex items-center gap-2">
              <button
                type="button"
                onclick={handleBreakdownClips}
                disabled={isBreakingDown}
                class="flex items-center gap-1.5 px-3 py-1.5 bg-purple-950 hover:bg-purple-900 text-amber-300 border border-purple-800 text-xs font-mono disabled:opacity-50 transition-colors"
                title="Automatically partition dialogue into timed scene clips"
              >
                <Wand2 class="w-3.5 h-3.5 {isBreakingDown ? 'animate-spin' : ''}" />
                <span>{isBreakingDown ? 'Parsing Scenes...' : 'Re-sync Scenes from Text'}</span>
              </button>
            </div>
          </div>
        </div>

        <!-- AI Revision Co-Pilot Card -->
        <div class="swiss-card p-5 border border-purple-900/60 bg-[#10071c] space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-purple-900/40 pb-3">
            <div class="flex items-center gap-2">
              <Bot class="w-4 h-4 text-amber-400" />
              <h2 class="text-xs font-bold text-white font-display">AI Script Assistant</h2>
              <span class="swiss-tag text-[9px] text-purple-400 font-mono">Interactive</span>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              {#if watchlistCreators.length > 0}
                <div class="flex items-center gap-1.5 px-2 py-1 bg-black border border-purple-900/70 text-[10px] font-mono">
                  <span class="text-slate-400">Voice:</span>
                  <select
                    value={selectedCreatorId ?? ''}
                    onchange={(e) => {
                      const val = e.currentTarget.value;
                      selectedCreatorId = val ? Number(val) : null;
                    }}
                    class="bg-transparent text-amber-300 font-mono text-[10px] focus:outline-none cursor-pointer max-w-[110px] sm:max-w-[140px] truncate"
                    title="Persona voice used for conversational AI script revisions"
                  >
                    <option value="" class="bg-[#10071c] text-slate-300">Default</option>
                    {#each watchlistCreators as creator}
                      <option value={creator.id} class="bg-[#10071c] text-amber-300">
                        {creator.creator_name}
                      </option>
                    {/each}
                  </select>
                </div>
              {/if}

              <!-- Active Engine Pill & Link to Settings -->
              <button
                type="button"
                onclick={() => appState.setModule('settings')}
                class="flex items-center gap-1.5 px-2.5 py-1 bg-black border border-purple-900/60 hover:border-amber-400/50 text-[10px] font-mono text-slate-300 hover:text-amber-300 transition-all self-start sm:self-auto"
                title="Click to configure AI providers and custom API keys in Settings"
              >
                <span class="w-1.5 h-1.5 rounded-full {hasCustomApiKey ? 'bg-emerald-400' : 'bg-amber-400'}"></span>
                <span class="font-bold text-slate-200">{activeProviderName}</span>
                <span class="text-purple-600">/</span>
                <span class="text-slate-400 truncate max-w-[80px]">{appState.preferences.ai_model || 'default'}</span>
                <Settings class="w-3 h-3 text-slate-500 ml-0.5" />
              </button>
            </div>
          </div>

          <!-- Engine Status & API Key Prompt -->
          <div class="p-2.5 bg-black/60 border {hasCustomApiKey ? 'border-emerald-900/40' : 'border-amber-500/40'} flex items-center justify-between gap-2.5 text-xs font-mono">
            <div class="flex items-start gap-2.5">
              <Sparkles class="w-3.5 h-3.5 {hasCustomApiKey ? 'text-emerald-400' : 'text-amber-400'} shrink-0 mt-0.5" />
              <div class="text-slate-300 text-[11px] leading-relaxed">
                {#if hasCustomApiKey}
                  <span class="text-emerald-400 font-bold">API Key Connected:</span> Revisions run directly on your saved <strong class="text-white">{activeProviderName}</strong> key.
                {:else}
                  <span class="text-amber-400 font-bold">API Key Required:</span> Save your personal {activeProviderName} API key to generate and revise scripts.
                {/if}
              </div>
            </div>
            {#if !hasCustomApiKey}
              <button
                type="button"
                onclick={() => (appState.apiKeyModalOpen = true)}
                class="px-2.5 py-1 bg-amber-400 hover:bg-amber-300 text-black font-bold text-[10px] shrink-0 transition-colors"
              >
                Set Up Key
              </button>
            {/if}
          </div>

          <!-- Quick Revision Action Chips -->
          <div class="space-y-1.5">
            <span class="block text-[10px] font-mono text-slate-400 tracking-wider">Quick Directives</span>
            <div class="flex flex-wrap gap-1.5">
              {#each REVISION_CHIPS as chip}
                <button
                  type="button"
                  onclick={() => handleReviseScript(chip.prompt)}
                  disabled={isRevising}
                  class="px-2.5 py-1 bg-purple-950/50 hover:bg-purple-900/70 border border-purple-800/60 hover:border-amber-400/50 text-[11px] font-mono text-purple-200 hover:text-amber-300 transition-all disabled:opacity-50"
                >
                  {chip.label}
                </button>
              {/each}
            </div>
          </div>

          <!-- Custom Revision Input Form -->
          <form onsubmit={(e) => { e.preventDefault(); handleReviseScript(); }} class="space-y-2">
            <div class="flex gap-2">
              <input
                type="text"
                bind:value={revisionInput}
                placeholder="Talk to AI: e.g. 'Make the tone more urgent', 'Cut 15 seconds', 'Add 2 concrete tips'..."
                disabled={isRevising}
                class="flex-1 px-3 py-2 bg-black border border-purple-900/80 text-xs font-mono text-slate-100 placeholder-slate-600 focus:outline-none focus:border-amber-400 disabled:opacity-50"
              />
              <button
                type="submit"
                disabled={isRevising || !revisionInput.trim()}
                class="flex items-center gap-1.5 px-4 py-2 bg-amber-400 hover:bg-amber-300 text-black text-xs font-bold font-display tracking-wider disabled:opacity-50 transition-all shrink-0"
              >
                {#if isRevising}
                  <span class="animate-pulse">...</span>
                  <span>Revising</span>
                {:else}
                  <Send class="w-3.5 h-3.5" />
                  <span>Send</span>
                {/if}
              </button>
            </div>
          </form>

          <!-- Revision Conversation / Activity Stream -->
          {#if revisionLog.length > 0}
            <div class="space-y-2.5 pt-2 border-t border-purple-900/30 max-h-56 overflow-y-auto pr-1">
              {#each revisionLog as item}
                {#if item.role === 'user'}
                  <div class="flex items-start gap-2 justify-end text-xs">
                    <div class="p-2.5 bg-purple-950/70 border border-purple-800 text-purple-200 font-mono text-[11px] max-w-[85%]">
                      <div class="flex items-center justify-between gap-3 text-[9px] text-purple-400 mb-1">
                        <span>You</span>
                        <span>{item.timestamp}</span>
                      </div>
                      <p>{item.text}</p>
                    </div>
                  </div>
                {:else}
                  <div class="flex items-start gap-2 text-xs">
                    <div class="p-2.5 bg-black border border-amber-500/30 text-slate-200 font-mono text-[11px] w-full space-y-1.5">
                      <div class="flex items-center justify-between text-[9px] text-amber-400 font-bold">
                        <span>{activeProviderName} Assistant</span>
                        <span class="text-slate-500 font-normal">{item.timestamp}</span>
                      </div>
                      <p class="text-slate-300">{item.text}</p>
                      {#if item.summary && item.summary.length > 0}
                        <div class="flex flex-wrap gap-1 pt-1">
                          {#each item.summary as change}
                            <span class="px-1.5 py-0.5 bg-amber-400/10 border border-amber-400/30 text-[10px] text-amber-300 font-mono">
                              ✓ {change}
                            </span>
                          {/each}
                        </div>
                      {/if}
                    </div>
                  </div>
                {/if}
              {/each}
            </div>
          {/if}
        </div>

        <!-- Generated Hooks & CTAs Card -->
        {#if (activeScript.generated_hooks && activeScript.generated_hooks.length > 0) || (activeScript.generated_ctas && activeScript.generated_ctas.length > 0)}
          <div class="swiss-card p-5 border border-purple-900/60 bg-[#10071c] space-y-4">
            {#if activeScript.generated_hooks && activeScript.generated_hooks.length > 0}
              <div class="space-y-2">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-2">
                    <Sparkles class="w-3.5 h-3.5 text-amber-400" />
                    <span class="swiss-tag text-amber-400">Opening Hooks</span>
                  </div>
                  <span class="text-[10px] font-mono text-slate-500">Click to insert into script</span>
                </div>
                {#each activeScript.generated_hooks as hook}
                  <div class="p-2.5 bg-black border border-purple-950 flex items-center justify-between gap-3 text-xs text-amber-300 font-mono group">
                    <span>"{hook}"</span>
                    <button
                      type="button"
                      onclick={() => insertTextSnippet(hook, 'start')}
                      class="px-2 py-1 bg-purple-950 hover:bg-amber-400 hover:text-black text-purple-200 text-[10px] font-mono shrink-0 transition-colors"
                    >
                      + Use Hook
                    </button>
                  </div>
                {/each}
              </div>
            {/if}

            {#if activeScript.generated_ctas && activeScript.generated_ctas.length > 0}
              <div class="space-y-2 pt-2 border-t border-purple-900/30">
                <div class="flex items-center gap-2">
                  <Sparkles class="w-3.5 h-3.5 text-purple-400" />
                  <span class="swiss-tag text-purple-300">Closing Calls to Action</span>
                </div>
                {#each activeScript.generated_ctas as cta}
                  <div class="p-2.5 bg-black border border-purple-950 flex items-center justify-between gap-3 text-xs text-slate-300 font-mono">
                    <span>"{cta}"</span>
                    <button
                      type="button"
                      onclick={() => insertTextSnippet(cta, 'end')}
                      class="px-2 py-1 bg-purple-950 hover:bg-amber-400 hover:text-black text-purple-200 text-[10px] font-mono shrink-0 transition-colors"
                    >
                      + Use CTA
                    </button>
                  </div>
                {/each}
              </div>
            {/if}

            {#if activeCreator && activeCreator.signature_hooks && activeCreator.signature_hooks.length > 0}
              <div class="space-y-2 pt-3 border-t border-purple-900/40">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1.5">
                    <Zap class="w-3.5 h-3.5 text-amber-400" />
                    <span class="swiss-tag text-amber-400">{activeCreator.creator_name}'s Hook Formulas</span>
                  </div>
                  <span class="text-[10px] font-mono text-purple-400">Watchlist</span>
                </div>
                {#each activeCreator.signature_hooks as hook}
                  <div class="p-2.5 bg-black border border-amber-400/30 flex items-center justify-between gap-3 text-xs text-amber-200 font-mono group">
                    <span>"{hook}"</span>
                    <button
                      type="button"
                      onclick={() => insertTextSnippet(hook, 'start')}
                      class="px-2 py-1 bg-amber-400 hover:bg-amber-300 text-black text-[10px] font-mono font-bold shrink-0 transition-colors"
                    >
                      + Use Hook
                    </button>
                  </div>
                {/each}
              </div>
            {/if}
          </div>
        {/if}
      </div>

      <!-- Right Column: Scene Breakdown (5 cols) -->
      <div class="lg:col-span-5 flex flex-col h-full min-w-0">
        <div class="swiss-card p-5 border border-purple-900/60 bg-[#10071c] flex flex-col flex-1 h-full space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-purple-900/40 pb-3">
            <div class="flex items-center gap-2 min-w-0">
              <Film class="w-4 h-4 text-amber-400 shrink-0" />
              <h2 class="font-bold text-sm text-white font-display shrink-0">Scenes</h2>
              <span class="text-[11px] font-mono text-slate-400 truncate">
                {clipsDurationTotal}s • {activeScript.clips?.length || 0} clips
              </span>
            </div>

            <div class="flex items-center gap-1.5 shrink-0 self-end sm:self-auto">
              <button
                type="button"
                onclick={() => {
                  teleprompterInitialSceneIndex = 0;
                  showTeleprompter = true;
                }}
                class="flex items-center gap-1 px-2.5 py-1 bg-amber-400 hover:bg-amber-300 text-black text-xs font-mono font-bold rounded transition-colors shadow-sm"
                title="Play All Scenes in Teleprompter"
              >
                <Play class="w-3 h-3 fill-black text-black" />
                <span>Play</span>
              </button>

              <button
                onclick={handleAddClip}
                class="flex items-center gap-1 px-2.5 py-1 bg-black border border-purple-800 text-slate-300 hover:text-white hover:border-amber-400/50 text-xs font-mono rounded transition-colors"
                title="Add Scene"
              >
                <Plus class="w-3.5 h-3.5 text-amber-400" />
                <span>Add</span>
              </button>
            </div>
          </div>

          {#if !activeScript.clips || activeScript.clips.length === 0}
            <div class="p-8 text-center border border-purple-900/40 text-slate-500 text-xs font-mono flex-1 flex flex-col items-center justify-center space-y-3 bg-black/40">
              <Layers class="w-8 h-8 text-purple-600/40" />
              <p>No scenes generated yet. Click Re-sync Clips to break down your script.</p>
            </div>
          {:else}
            <div class="space-y-3 overflow-y-auto flex-1 pr-1 min-h-0">
              {#each activeScript.clips as clip, idx}
                <div use:reveal={{ delay: Math.min(idx * 50, 300) }} class="swiss-card swiss-card-hover p-4 border border-purple-900/70 bg-black/60 hover:border-amber-400/40 transition-all space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-2">
                      <span class="w-5 h-5 bg-amber-400 text-black font-bold font-mono text-xs flex items-center justify-center">
                        {clip.clip_number}
                      </span>
                      <span class="text-xs font-bold text-white font-display">Scene {clip.clip_number}</span>
                    </div>

                    <div class="flex items-center gap-2">
                      <div class="flex items-center gap-1 text-[10px] font-mono text-slate-400">
                        <Clock class="w-3 h-3 text-amber-400" />
                        <input
                          type="number"
                          bind:value={clip.estimated_duration}
                          class="w-10 bg-black border border-purple-900 px-1 text-center text-amber-400 text-xs font-mono"
                        />
                        <span>s</span>
                      </div>

                      {#if clip.audio_url}
                        <button
                          type="button"
                          onclick={() => (showVoiceoverModal = true)}
                          class="flex items-center gap-1 px-1.5 py-0.5 bg-emerald-950/70 border border-emerald-800/80 text-[10px] font-mono text-emerald-300 hover:bg-emerald-900/60 rounded"
                          title="Voiceover audio ready • Click to view in Voiceover studio"
                        >
                          <Volume2 class="w-3 h-3 text-emerald-400" />
                          <span>Voice</span>
                        </button>
                      {/if}

                      <button
                        type="button"
                        onclick={() => {
                          teleprompterInitialSceneIndex = idx;
                          showTeleprompter = true;
                        }}
                        class="p-1 text-amber-400 hover:text-amber-300 hover:bg-amber-400/10 rounded transition-colors"
                        title={`Play Scene ${clip.clip_number} in Teleprompter`}
                      >
                        <Play class="w-3.5 h-3.5 fill-current" />
                      </button>

                      <button
                        onclick={() => handleRemoveClip(idx)}
                        class="text-slate-600 hover:text-rose-400 p-1"
                        title="Delete Scene"
                      >
                        <Trash2 class="w-3.5 h-3.5" />
                      </button>
                    </div>
                  </div>

                  <div>
                    <label for={`scene-dialogue-${clip.clip_number}`} class="block swiss-tag text-slate-400 mb-1">
                      Spoken Dialogue
                    </label>
                    <textarea
                      id={`scene-dialogue-${clip.clip_number}`}
                      bind:value={clip.spoken_dialogue}
                      rows={2}
                      placeholder="Spoken words..."
                      class="w-full p-2 bg-black border border-purple-950 text-xs text-slate-200 font-mono focus:outline-none focus:border-amber-400"
                    ></textarea>
                  </div>

                  <div class="grid grid-cols-2 gap-2 text-[11px]">
                    <div>
                      <label for={`scene-visual-${clip.clip_number}`} class="block swiss-tag text-slate-500 mb-0.5">Visual Cues</label>
                      <input
                        id={`scene-visual-${clip.clip_number}`}
                        type="text"
                        bind:value={clip.visual_direction}
                        placeholder="e.g. Punch-in zoom"
                        class="w-full px-2 py-1 bg-black border border-purple-950 text-xs text-slate-300 font-mono focus:outline-none focus:border-amber-400"
                      />
                    </div>

                    <div>
                      <label for={`scene-text-${clip.clip_number}`} class="block swiss-tag text-slate-500 mb-0.5">On-Screen Text</label>
                      <input
                        id={`scene-text-${clip.clip_number}`}
                        type="text"
                        bind:value={clip.on_screen_text}
                        placeholder="TEXT OVERLAY"
                        class="w-full px-2 py-1 bg-black border border-purple-950 text-xs text-amber-300 font-mono focus:outline-none focus:border-amber-400"
                      />
                    </div>
                  </div>
                </div>
              {/each}
            </div>
          {/if}
        </div>
      </div>
    </div>
  {/if}

  {#if activeScript}
    <ScriptTeleprompterModal
      script={activeScript}
      isOpen={showTeleprompter}
      initialSceneIndex={teleprompterInitialSceneIndex}
      onClose={() => (showTeleprompter = false)}
    />

    <ScriptVoiceoverModal
      script={activeScript}
      isOpen={showVoiceoverModal}
      onClose={() => (showVoiceoverModal = false)}
      onScriptUpdated={(updated) => {
        activeScript = updated;
        const idx = scripts.findIndex((s) => s.id === updated.id);
        if (idx !== -1) scripts[idx] = updated;
      }}
    />
  {/if}
</div>
