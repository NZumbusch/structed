<script lang="ts">
  // Comments on passages of the text, like in Word: with room beside the page they all stand
  // in a column to the right, each at the height of its passage; the one at the cursor can be
  // written in. Without room (phones, library panel open) only that one shows, just below
  // its passage. "Done" saves and closes; "Resolve" removes the comment, with Undo.
  import { prose } from '../lib/prosefield';
  import type { Editor } from '@tiptap/core';
  import { tick as svelteTick, untrack } from 'svelte';
  import Icon from './Icon.svelte';
  import { t } from '../lib/i18n';
  import { ui } from '../lib/ui.svelte';
  import { addComment, allComments, commentAt, findComment, removeComment, restoreComment, setCommentText, type CommentAt } from '../lib/textComment';

  let {
    editor,
    editors,
    tick,
    scrollTick,
    scroller,
    paper
  }: {
    editor: () => Editor | undefined;
    editors: () => Editor[];
    tick: number;
    scrollTick: number;
    scroller: HTMLElement | undefined;
    paper: HTMLElement | undefined;
  } = $props();

  /** the comment being written or read at the cursor */
  let shown = $state<{ editor: Editor; c: CommentAt } | null>(null);
  let draft = $state('');
  let box = $state<HTMLElement>();
  let area = $state<HTMLTextAreaElement>();
  /** the card was closed here: it stays closed until the cursor moves */
  let closedAt: { id: string; head: number } | null = null;
  let winW = $state(innerWidth);
  let winH = $state(innerHeight);

  const inCard = () => !!box && box.contains(document.activeElement);

  /** a comment without words when it is left behind is removed again */
  function dropIfEmpty(s: { editor: Editor; c: CommentAt } | null) {
    if (!s || draft.trim() || s.c.text.trim()) return;
    const c = findComment(s.editor, s.c.id);
    if (c && !c.text.trim()) removeComment(s.editor, c);
  }

  $effect(() => {
    void tick;
    untrack(() => {
      if (inCard()) return;
      const e = editor();
      if (!e || !e.isFocused) return;
      const c = commentAt(e);
      if (c && closedAt && c.id === closedAt.id && e.state.selection.head === closedAt.head) return;
      closedAt = null;
      if (c && shown && shown.c.id === c.id) {
        shown = { editor: e, c };
        return;
      }
      save();
      dropIfEmpty(shown);
      shown = c ? { editor: e, c } : null;
      draft = c?.text ?? '';
    });
  });

  function save() {
    if (!shown) return;
    const c = findComment(shown.editor, shown.c.id);
    if (c && c.text !== draft) setCommentText(shown.editor, c, draft);
  }

  /** comment the selected text and start writing */
  export async function start(e: Editor) {
    save();
    const c = addComment(e);
    if (!c) return false;
    shown = { editor: e, c };
    draft = '';
    await svelteTick();
    area?.focus();
    return true;
  }

  /** "Resolve": the comment goes (its words saved first), with Undo in the message */
  function resolve() {
    if (!shown) return;
    save();
    const ed = shown.editor;
    const c = findComment(ed, shown.c.id);
    shown = null;
    if (!c) return;
    const passage = ed.state.doc.textBetween(c.from, c.to, ' ', ' ');
    removeComment(ed, c);
    ed.commands.focus();
    if (c.text.trim())
      ui.toast(t('Comment resolved'), { action: { label: t('Undo'), run: () => void (restoreComment(ed, c, passage) || ui.toast(t('The passage has changed; the comment could not be brought back'), { kind: 'error' })) } }, 8000);
  }
  /** "Done": saved, the card closes */
  function close() {
    if (!shown) return;
    save();
    const s = shown;
    dropIfEmpty(s);
    shown = null;
    s.editor.commands.focus();
    closedAt = { id: s.c.id, head: s.editor.state.selection.head };
  }

  /** open a comment from the margin: the cursor goes to the end of its passage */
  function openComment(ed: Editor, c: CommentAt) {
    save();
    dropIfEmpty(shown);
    closedAt = null;
    ed.chain().focus(undefined, { scrollIntoView: false }).setTextSelection(c.to).run();
    shown = { editor: ed, c };
    draft = c.text;
    void svelteTick().then(() => area?.focus());
  }

  // ---------- where the cards go ----------
  const MARGIN_W = 260;
  /**
   * The column beside the page, when there is room for it. It lives inside the scrolling
   * area, in the coordinates of its content: the browser scrolls it with the text, so the
   * cards never lag behind (no repositioning on scroll).
   */
  const column = $derived.by(() => {
    void tick;
    void winW;
    void winH;
    if (!scroller || !paper || ui.narrow) return null;
    const s = scroller.getBoundingClientRect();
    const p = paper.getBoundingClientRect();
    const room = s.right - p.right;
    if (room < 200) return null;
    const width = Math.min(MARGIN_W, room - 24);
    // the page's right padding is free too: the column starts just past the text
    const left = Math.min(p.right - 8, s.right - width - 16) - s.left + scroller.scrollLeft;
    return { left, width };
  });

  /** moves the column into the scrolling area */
  function into(node: HTMLElement, target: HTMLElement | undefined) {
    target?.appendChild(node);
    return { destroy: () => node.remove() };
  }

  /** every comment of the text at the height of its passage (in the content's coordinates) */
  let heights = $state<Record<string, number>>({});
  const cards = $derived.by(() => {
    void tick;
    const col = column;
    if (!col || !scroller) return [];
    // the scroll position at this moment, so a re-layout while scrolled stays right
    const origin = scroller.getBoundingClientRect().top - scroller.scrollTop;
    const list: { ed: Editor; c: CommentAt; want: number }[] = [];
    for (const ed of editors()) {
      if (ed.isDestroyed) continue;
      for (const c of allComments(ed)) {
        try {
          list.push({ ed, c, want: ed.view.coordsAtPos(c.from).top - origin - 4 });
        } catch {
          /* not laid out */
        }
      }
    }
    list.sort((a, b) => a.want - b.want);
    // stack them so none covers another: the open card stands at its passage, the
    // others move down below it and up above it (without one open: all from the top)
    const h = (id: string) => (heights[id] ?? 44) + 8;
    const open = list.findIndex((x) => !!shown && shown.c.id === x.c.id && shown.editor === x.ed);
    const tops = list.map((x) => x.want);
    const start = open >= 0 ? open : 0;
    for (let i = start + 1; i < list.length; i++) tops[i] = Math.max(list[i].want, tops[i - 1] + h(list[i - 1].c.id));
    for (let i = start - 1; i >= 0; i--) tops[i] = Math.min(list[i].want, tops[i + 1] - h(list[i].c.id));
    return list.map((x, i) => ({ ed: x.ed, c: x.c, top: Math.max(0, tops[i]), open: i === open }));
  });

  /** without a column: the open comment just below its passage */
  const pos = $derived.by(() => {
    void scrollTick;
    void tick;
    if (!shown || column) return null;
    try {
      const c = findComment(shown.editor, shown.c.id);
      if (!c) return null;
      const a = shown.editor.view.coordsAtPos(c.from);
      const b = shown.editor.view.coordsAtPos(c.to);
      const left = Math.max(8, Math.min(a.left, window.innerWidth - 300));
      return { left, top: Math.max(a.bottom, b.bottom) + 6 };
    } catch {
      return null;
    }
  });

  function keys(e: KeyboardEvent) {
    if (e.key === 'Escape') {
      e.preventDefault();
      e.stopPropagation();
      close();
    } else if (e.key === 'Enter' && (e.ctrlKey || e.metaKey)) {
      e.preventDefault();
      close();
    }
  }
</script>

<svelte:window bind:innerWidth={winW} bind:innerHeight={winH} />

{#snippet editorCard()}
  <textarea bind:this={area} use:prose bind:value={draft} rows="3" placeholder={t('Comment on this passage…')} aria-label={t('Comment')}></textarea>
  <div class="row">
    <button class="btn sm ghost" title={t('Resolve (removes the comment; Undo brings it back)')} onclick={resolve}><Icon name="check" size={13} />{t('Resolve')}</button>
    <span class="grow"></span>
    <button class="btn sm primary" title="{t('Save and close')} (Ctrl+Enter / Esc)" onclick={close}>{t('Done')}</button>
  </div>
{/snippet}

{#if column}
  <div class="layer" use:into={scroller} style="left:{column.left}px; width:{column.width}px" aria-label={t('Comments')} role="region">
    {#each cards as k (k.c.id)}
      {#if k.open}
        <!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
        <div
          class="card open"
          bind:this={box}
          bind:clientHeight={heights[k.c.id]}
          role="group"
          aria-label={t('Comment')}
          style="top:{k.top}px"
          onfocusout={() => setTimeout(() => !inCard() && save(), 0)}
          onkeydown={keys}
        >
          {@render editorCard()}
        </div>
      {:else}
        <button class="card" bind:clientHeight={heights[k.c.id]} style="top:{k.top}px" title={t('Open comment')} onclick={() => openComment(k.ed, k.c)}>
          <span class="txt">{k.c.text || t('(empty)')}</span>
        </button>
      {/if}
    {/each}
  </div>
{:else if shown && pos}
  <!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
  <div class="card open pop" bind:this={box} role="group" aria-label={t('Comment')} style="left:{pos.left}px; top:{pos.top}px" onfocusout={() => setTimeout(() => !inCard() && save(), 0)} onkeydown={keys}>
    {@render editorCard()}
  </div>
{/if}

<style>
  .layer {
    position: absolute;
    top: 0;
    height: 0;
    z-index: 2;
    pointer-events: none;
  }
  .card {
    position: absolute;
    left: 0;
    right: 0;
    pointer-events: auto;
    display: grid;
    gap: 6px;
    padding: 7px 9px;
    border: 1px solid var(--border);
    border-left: 3px solid color-mix(in srgb, var(--warn) 70%, transparent);
    border-radius: 8px;
    background: var(--surface);
    color: var(--text);
    font: inherit;
    font-size: 0.85rem;
    line-height: 1.4;
    text-align: left;
  }
  button.card {
    cursor: pointer;
    box-shadow: none;
  }
  button.card:hover {
    border-color: color-mix(in srgb, var(--warn) 55%, var(--border));
  }
  .txt {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    display: -webkit-box;
    -webkit-line-clamp: 6;
    line-clamp: 6;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .card.open {
    border-left-color: var(--warn);
    box-shadow: var(--shadow);
    z-index: 1;
  }
  .pop {
    position: fixed;
    z-index: 5;
    width: min(290px, calc(100vw - 16px));
    right: auto;
  }
  textarea {
    width: 100%;
    resize: vertical;
    min-height: 3.4em;
    padding: 5px 7px;
    border: 1px solid var(--border);
    border-radius: 6px;
    background: var(--bg);
    color: var(--text);
    font: inherit;
  }
  .row {
    display: flex;
    align-items: center;
    gap: 4px;
  }
  .grow {
    flex: 1;
  }
  @media print {
    .layer,
    .pop {
      display: none;
    }
  }
</style>
