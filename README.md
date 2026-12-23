import React, { useState, useEffect, useRef } from 'react';

const STORAGE_KEY = 'knit_pattern_studio_v1';

// 기본 뜨개 기호 목록 (필요에 따라 자유롭게 추가 가능)
const SYMBOLS = [
  { id: '', label: '없음', display: '' },
  { id: 'X', label: '짧은', display: '×' },
  { id: 'T', label: '긴뜨', display: 'T' },
  { id: 'V', label: '늘림', display: 'V' },
  { id: 'A', label: '줄임', display: '∧' },
  { id: 'O', label: '사슬', display: '○' },
  { id: 'P', label: '겉뜨', display: '·' },
  { id: 'K', label: '안뜨', display: '—' },
];

const DEFAULT_PALETTE = [
  '#F5F5F7', // 화이트
  '#2C2C2E', // 차콜 블랙
  '#FF6B35', // 오렌지
  '#4B96FF', // 블루
  '#E2F2D5', // 세이지 그린
  '#FFA59E', // 코랄 핑크
  '#FFD60A', // 옐로우
];

const createEmptyGrid = (rows, cols, bgColor = '#F5F5F7') =>
  Array.from({ length: rows }, () =>
    Array.from({ length: cols }, () => ({ color: bgColor, symbol: '' }))
  );

// 배경색 밝기에 따라 기호 글자색(흑/백) 자동 결정
const getContrastText = (hex) => {
  if (!hex || hex.length < 7) return '#111111';
  const r = parseInt(hex.slice(1, 3), 16);
  const g = parseInt(hex.slice(3, 5), 16);
  const b = parseInt(hex.slice(5, 7), 16);
  const yiq = (r * 299 + g * 587 + b * 114) / 1000;
  return yiq >= 135 ? '#111111' : '#FFFFFF';
};

export default function App() {
  // 초기 상태 로드 (localStorage)
  const loadInitialState = () => {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) return JSON.parse(saved);
    } catch (e) {
      console.error('Failed to load state', e);
    }
    return {
      rows: 5,
      cols: 5,
      grid: createEmptyGrid(5, 5, '#F5F5F7'),
      palette: DEFAULT_PALETTE,
    };
  };

  const initial = loadInitialState();

  const [rows, setRows] = useState(initial.rows);
  const [cols, setCols] = useState(initial.cols);
  const [grid, setGrid] = useState(initial.grid);
  const [palette, setPalette] = useState(initial.palette);

  // 입력 폼용 상태
  const [inputRows, setInputRows] = useState(String(initial.rows));
  const [inputCols, setInputCols] = useState(String(initial.cols));
  const [repeatX, setRepeatX] = useState(3);
  const [repeatY, setRepeatY] = useState(2);

  // 도구 상태
  const [selectedColor, setSelectedColor] = useState(initial.palette[2] || '#FF6B35');
  const [customColor, setCustomColor] = useState('#FF6B35');
  const [selectedSymbol, setSelectedSymbol] = useState('');
  const [toolMode, setToolMode] = useState('paint'); // 'paint' | 'colorOnly' | 'symbolOnly' | 'scroll'
  const [cellSize, setCellSize] = useState(40);
  const [history, setHistory] = useState([]);
  const [showSettings, setShowSettings] = useState(false);

  const isDrawingRef = useRef(false);
  const lastCellRef = useRef(null);

  // localStorage 자동 저장
  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify({ rows, cols, grid, palette }));
    } catch (e) {
      console.error('Failed to save state', e);
    }
  }, [rows, cols, grid, palette]);

  // 실행 취소용 스냅샷 저장
  const pushHistory = () => {
    setHistory((prev) => [...prev.slice(-19), { rows, cols, grid: grid.map((r) => r.map((c) => ({ ...c }))) }]);
  };

  const handleUndo = () => {
    if (history.length === 0) return;
    const last = history[history.length - 1];
    setRows(last.rows);
    setCols(last.cols);
    setInputRows(String(last.rows));
    setInputCols(String(last.cols));
    setGrid(last.grid);
    setHistory((prev) => prev.slice(0, -1));
  };

  // 셀 칠하기 / 기호 찍기
  const applyToolToCell = (rIdx, cIdx) => {
    const key = `${rIdx}-${cIdx}`;
    if (lastCellRef.current === key) return;
    lastCellRef.current = key;

    setGrid((prev) => {
      const next = prev.map((row) => row.slice());
      const cell = { ...next[rIdx][cIdx] };

      if (toolMode === 'paint') {
        cell.color = selectedColor;
        cell.symbol = selectedSymbol;
      } else if (toolMode === 'colorOnly') {
        cell.color = selectedColor;
      } else if (toolMode === 'symbolOnly') {
        cell.symbol = selectedSymbol;
      }
      next[rIdx][cIdx] = cell;
      return next;
    });
  };

  // 터치/마우스 좌표로 셀 인덱스 찾기 (아이폰 드래그 핵심)
  const handlePointerAtPoint = (clientX, clientY) => {
    const el = document.elementFromPoint(clientX, clientY);
    if (!el) return;
    const cellEl = el.closest('[data-row][data-col]');
    if (!cellEl) return;
    const r = Number(cellEl.getAttribute('data-row'));
    const c = Number(cellEl.getAttribute('data-col'));
    if (!Number.isNaN(r) && !Number.isNaN(c)) {
      applyToolToCell(r, c);
    }
  };

  const onPointerDown = (e, rIdx, cIdx) => {
    if (toolMode === 'scroll') return;
    e.preventDefault();
    pushHistory();
    isDrawingRef.current = true;
    lastCellRef.current = null;
    applyToolToCell(rIdx, cIdx);
  };

  const onPointerMove = (e) => {
    if (!isDrawingRef.current || toolMode === 'scroll') return;
    e.preventDefault();
    handlePointerAtPoint(e.clientX, e.clientY);
  };

  const onPointerUp = () => {
    isDrawingRef.current = false;
    lastCellRef.current = null;
  };

  // 코수/단수 크기 변경 적용 (기존 그림 최대한 유지)
  const handleApplySize = () => {
    const nextRows = Math.max(1, Math.min(100, parseInt(inputRows, 10) || rows));
    const nextCols = Math.max(1, Math.min(100, parseInt(inputCols, 10) || cols));
    pushHistory();

    const newGrid = Array.from({ length: nextRows }, (_, r) =>
      Array.from({ length: nextCols }, (_, c) => {
        // 아래쪽(마지막 단) 기준으로 기존 데이터 유지
        const srcRow = r - (nextRows - rows);
        const srcCol = c;
        if (srcRow >= 0 && srcRow < rows && srcCol >= 0 && srcCol < cols) {
          return { ...grid[srcRow][srcCol] };
        }
        return { color: '#F5F5F7', symbol: '' };
      })
    );

    setRows(nextRows);
    setCols(nextCols);
    setInputRows(String(nextRows));
    setInputCols(String(nextCols));
    setGrid(newGrid);
    setShowSettings(false);
  };

  // 반복 패턴(타일링) 생성: 현재 그리드를 가로 repeatX × 세로 repeatY 번 반복
  const handleRepeatPattern = () => {
    const rx = Math.max(1, Math.min(10, parseInt(repeatX, 10) || 1));
    const ry = Math.max(1, Math.min(10, parseInt(repeatY, 10) || 1));
    if (rx === 1 && ry === 1) return;

    const newRows = rows * ry;
    const newCols = cols * rx;
    if (newRows > 120 || newCols > 120) {
      alert('반복 후 크기가 너무 큽니다 (최대 120코 × 120단).');
      return;
    }

    pushHistory();
    const newGrid = Array.from({ length: newRows }, (_, r) =>
      Array.from({ length: newCols }, (_, c) => ({
        ...grid[r % rows][c % cols],
      }))
    );

    setRows(newRows);
    setCols(newCols);
    setInputRows(String(newRows));
    setInputCols(String(newCols));
    setGrid(newGrid);
    // 반복 후 한눈에 보이도록 셀 크기 자동 축소
    if (newCols > 15 && cellSize > 26) setCellSize(26);
    setShowSettings(false);
  };

  // 팔레트에 현재 선택한 자유 색상 추가
  const handleAddColor = () => {
    if (!palette.includes(customColor)) {
      setPalette((prev) => [...prev, customColor]);
    }
    setSelectedColor(customColor);
  };

  // 도안 초기화
  const handleClear = () => {
    if (!window.confirm('현재 도안을 모두 지울까요?')) return;
    pushHistory();
    setGrid(createEmptyGrid(rows, cols, '#F5F5F7'));
  };

  return (
    <div
      style={styles.app}
      onPointerUp={onPointerUp}
      onPointerCancel={onPointerUp}
      onPointerLeave={onPointerUp}
    >
      {/* 상단 헤더 */}
      <header style={styles.header}>
        <div>
          <h1 style={styles.title}>뜨개 패턴 스튜디오</h1>
          <span style={styles.subtitle}>
            {cols}코 × {rows}단
          </span>
        </div>
        <div style={styles.headerActions}>
          <button
            onClick={handleUndo}
            disabled={history.length === 0}
            style={{
              ...styles.iconBtn,
              opacity: history.length === 0 ? 0.4 : 1,
            }}
          >
            실행취소
          </button>
          <button
            onClick={() => setShowSettings((v) => !v)}
            style={{
              ...styles.iconBtn,
              backgroundColor: showSettings ? '#4B96FF' : '#2C2C2E',
              color: '#FFF',
            }}
          >
            크기·반복
          </button>
        </div>
      </header>

      {/* 크기 설정 & 반복 패턴(타일링) 패널 */}
      {showSettings && (
        <section style={styles.panel}>
          <div style={styles.panelRow}>
            <span style={styles.panelLabel}>코수(가로) × 단수(세로)</span>
            <div style={styles.inlineGroup}>
              <input
                type="number"
                min="1"
                max="100"
                value={inputCols}
                onChange={(e) => setInputCols(e.target.value)}
                style={styles.numInput}
              />
              <span>×</span>
              <input
                type="number"
                min="1"
                max="100"
                value={inputRows}
                onChange={(e) => setInputRows(e.target.value)}
                style={styles.numInput}
              />
              <button onClick={handleApplySize} style={styles.primaryBtn}>
                적용
              </button>
            </div>
          </div>

          <div style={styles.divider} />

          <div style={styles.panelRow}>
            <span style={styles.panelLabel}>현재 패턴 반복 ({cols}×{rows})</span>
            <div style={styles.inlineGroup}>
              <span style={styles.smallText}>가로</span>
              <input
                type="number"
                min="1"
                max="10"
                value={repeatX}
                onChange={(e) => setRepeatX(e.target.value)}
                style={styles.numInput}
              />
              <span style={styles.smallText}>세로</span>
              <input
                type="number"
                min="1"
                max="10"
                value={repeatY}
                onChange={(e) => setRepeatY(e.target.value)}
                style={styles.numInput}
              />
              <button onClick={handleRepeatPattern} style={styles.accentBtn}>
                반복 생성
              </button>
            </div>
          </div>

          <div style={styles.divider} />

          <div style={styles.panelRow}>
            <span style={styles.panelLabel}>칸 크기 ({cellSize}px)</span>
            <div style={styles.inlineGroup}>
              <input
                type="range"
                min="18"
                max="56"
                value={cellSize}
                onChange={(e) => setCellSize(Number(e.target.value))}
                style={{ width: 120 }}
              />
              <button onClick={handleClear} style={styles.dangerBtn}>
                초기화
              </button>
            </div>
          </div>
        </section>
      )}

      {/* 모드 선택 바 (드래그 칠하기 vs 화면 이동 분리) */}
      <div style={styles.modeBar}>
        {[
          { id: 'paint', label: '배색+기호' },
          { id: 'colorOnly', label: '배색만' },
          { id: 'symbolOnly', label: '기호만' },
          { id: 'scroll', label: '화면이동' },
        ].map((m) => (
          <button
            key={m.id}
            onClick={() => setToolMode(m.id)}
            style={{
              ...styles.modeBtn,
              backgroundColor: toolMode === m.id ? '#4B96FF' : '#1c1c1e',
              color: toolMode === m.id ? '#FFFFFF' : '#A1A1A6',
              fontWeight: toolMode === m.id ? 600 : 400,
            }}
          >
            {m.label}
          </button>
        ))}
      </div>

      {/* 메인 도안 그리드 영역 */}
      <main
        style={{
          ...styles.canvasWrapper,
          overflow: toolMode === 'scroll' ? 'auto' : 'hidden',
          touchAction: toolMode === 'scroll' ? 'auto' : 'none',
        }}
        onPointerMove={onPointerMove}
      >
        <div style={styles.gridContainer}>
          {grid.map((row, rIdx) => {
            // 뜨개질 도안 방식: 아래쪽이 1단
            const rowNum = rows - rIdx;
            return (
              <div key={rIdx} style={styles.gridRow}>
                {row.map((cell, cIdx) => (
                  <div
                    key={cIdx}
                    data-row={rIdx}
                    data-col={cIdx}
                    onPointerDown={(e) => onPointerDown(e, rIdx, cIdx)}
                    style={{
                      width: cellSize,
                      height: cellSize,
                      backgroundColor: cell.color,
                      color: getContrastText(cell.color),
                      fontSize: Math.max(11, Math.floor(cellSize * 0.48)),
                      ...styles.cell,
                    }}
                  >
                    {cell.symbol}
                  </div>
                ))}
                {/* 오른쪽 단수 번호 */}
                <div style={{ ...styles.rowNumber, height: cellSize }}>{rowNum}</div>
              </div>
            );
          })}

          {/* 하단 코수 번호 (뜨개질 도안 방식: 오른쪽이 1코) */}
          <div style={styles.colNumberRow}>
            {Array.from({ length: cols }, (_, cIdx) => (
              <div key={cIdx} style={{ ...styles.colNumber, width: cellSize }}>
                {cols - cIdx}
              </div>
            ))}
            <div style={{ width: 28 }} />
          </div>
        </div>
      </main>

      {/* 하단 도구 모음 (기호 + 자유 색상 팔레트) */}
      <footer style={styles.footer}>
        {/* 기호 선택 줄 */}
        <div style={styles.scrollStrip}>
          {SYMBOLS.map((sym) => {
            const active = selectedSymbol === sym.display;
            return (
              <button
                key={sym.id || 'none'}
                onClick={() => setSelectedSymbol(sym.display)}
                style={{
                  ...styles.symbolBtn,
                  borderColor: active ? '#4B96FF' : '#333',
                  backgroundColor: active ? '#2C2C2E' : '#1c1c1e',
                }}
              >
                <span style={{ fontSize: 16, fontWeight: 600 }}>
                  {sym.display || '빈'}
                </span>
                <span style={{ fontSize: 10, color: '#999' }}>{sym.label}</span>
              </button>
            );
          })}
        </div>

        {/* 자유 색상 선택 + 팔레트 줄 */}
        <div style={styles.paletteBar}>
          <div style={styles.customPickerWrap}>
            <input
              type="color"
              value={customColor}
              onChange={(e) => {
                setCustomColor(e.target.value);
                setSelectedColor(e.target.value);
              }}
              style={styles.colorInput}
              aria-label="자유 색상 선택"
            />
            <button onClick={handleAddColor} style={styles.addColorBtn}>
              +저장
            </button>
          </div>

          <div style={styles.scrollStrip}>
            {palette.map((color) => {
              const active = selectedColor.toLowerCase() === color.toLowerCase();
              return (
                <button
                  key={color}
                  onClick={() => setSelectedColor(color)}
                  style={{
                    ...styles.swatch,
                    backgroundColor: color,
                    boxShadow: active ? '0 0 0 2px #121212, 0 0 0 4px #4B96FF' : 'inset 0 0 0 1px rgba(255,255,255,0.2)',
                  }}
                  aria-label={`색상 ${color}`}
                />
              );
            })}
          </div>
        </div>
      </footer>
    </div>
  );
}

const styles = {
  app: {
    display: 'flex',
    flexDirection: 'column',
    height: '100dvh',
    backgroundColor: '#121212',
    color: '#F5F5F7',
    fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
    userSelect: 'none',
    WebkitUserSelect: 'none',
    overflow: 'hidden',
  },
  header: {
    display: 'flex',
    justifyContent: 'space-between',
    alignItems: 'center',
    padding: 'max(12px, env(safe-area-inset-top)) 16px 10px',
    backgroundColor: '#1c1c1e',
    borderBottom: '1px solid #2C2C2E',
  },
  title: {
    margin: 0,
    fontSize: 17,
    fontWeight: 700,
    letterSpacing: '-0.3px',
  },
  subtitle: {
    fontSize: 12,
    color: '#4B96FF',
    fontWeight: 600,
  },
  headerActions: {
    display: 'flex',
    gap: 8,
  },
  iconBtn: {
    padding: '7px 12px',
    borderRadius: 8,
    border: 'none',
    backgroundColor: '#2C2C2E',
    color: '#F5F5F7',
    fontSize: 13,
    fontWeight: 600,
    cursor: 'pointer',
  },
  panel: {
    backgroundColor: '#1c1c1e',
    padding: '12px 16px',
    borderBottom: '1px solid #2C2C2E',
    display: 'flex',
    flexDirection: 'column',
    gap: 10,
  },
  panelRow: {
    display: 'flex',
    justifyContent: 'space-between',
    alignItems: 'center',
    gap: 8,
    flexWrap: 'wrap',
  },
  panelLabel: {
    fontSize: 13,
    color: '#E5E5EA',
    fontWeight: 600,
  },
  inlineGroup: {
    display: 'flex',
    alignItems: 'center',
    gap: 6,
  },
  smallText: {
    fontSize: 12,
    color: '#98989D',
  },
  numInput: {
    width: 48,
    padding: '6px 4px',
    borderRadius: 8,
    border: '1px solid #3A3A3C',
    backgroundColor: '#121212',
    color: '#FFF',
    textAlign: 'center',
    fontSize: 14,
  },
  primaryBtn: {
    padding: '6px 12px',
    borderRadius: 8,
    border: 'none',
    backgroundColor: '#4B96FF',
    color: '#FFF',
    fontSize: 13,
    fontWeight: 600,
  },
  accentBtn: {
    padding: '6px 12px',
    borderRadius: 8,
    border: 'none',
    backgroundColor: '#E2F2D5',
    color: '#121212',
    fontSize: 13,
    fontWeight: 700,
  },
  dangerBtn: {
    padding: '6px 10px',
    borderRadius: 8,
    border: 'none',
    backgroundColor: '#FFA59E',
    color: '#121212',
    fontSize: 12,
    fontWeight: 700,
  },
  divider: {
    height: 1,
    backgroundColor: '#2C2C2E',
  },
  modeBar: {
    display: 'grid',
    gridTemplateColumns: 'repeat(4, 1fr)',
    gap: 6,
    padding: '8px 12px',
    backgroundColor: '#121212',
  },
  modeBtn: {
    padding: '8px 4px',
    borderRadius: 8,
    border: '1px solid #2C2C2E',
    fontSize: 12,
    cursor: 'pointer',
  },
  canvasWrapper: {
    flex: 1,
    display: 'flex',
    justifyContent: 'center',
    alignItems: 'center',
    padding: 12,
    WebkitOverflowScrolling: 'touch',
  },
  gridContainer: {
    display: 'inline-flex',
    flexDirection: 'column',
  },
  gridRow: {
    display: 'flex',
    alignItems: 'center',
  },
  cell: {
    boxSizing: 'border-box',
    border: '0.5px solid rgba(0, 0, 0, 0.25)',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    fontWeight: 700,
    lineHeight: 1,
    flexShrink: 0,
  },
  rowNumber: {
    width: 28,
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    fontSize: 11,
    color: '#98989D',
    fontVariantNumeric: 'tabular-nums',
  },
  colNumberRow: {
    display: 'flex',
    marginTop: 4,
  },
  colNumber: {
    textAlign: 'center',
    fontSize: 11,
    color: '#98989D',
    fontVariantNumeric: 'tabular-nums',
    flexShrink: 0,
  },
  footer: {
    backgroundColor: '#1c1c1e',
    borderTop: '1px solid #2C2C2E',
    padding: '10px 12px max(12px, env(safe-area-inset-bottom))',
    display: 'flex',
    flexDirection: 'column',
    gap: 10,
  },
  scrollStrip: {
    display: 'flex',
    gap: 8,
    overflowX: 'auto',
    padding: '2px 2px',
    WebkitOverflowScrolling: 'touch',
  },
  symbolBtn: {
    minWidth: 46,
    height: 44,
    borderRadius: 10,
    border: '1.5px solid #333',
    color: '#FFF',
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
    justifyContent: 'center',
    flexShrink: 0,
    gap: 1,
  },
  paletteBar: {
    display: 'flex',
    alignItems: 'center',
    gap: 10,
  },
  customPickerWrap: {
    display: 'flex',
    alignItems: 'center',
    gap: 4,
    flexShrink: 0,
    paddingRight: 8,
    borderRight: '1px solid #2C2C2E',
  },
  colorInput: {
    width: 34,
    height: 34,
    padding: 0,
    border: 'none',
    borderRadius: 8,
    backgroundColor: 'transparent',
    cursor: 'pointer',
  },
  addColorBtn: {
    padding: '6px 8px',
    borderRadius: 8,
    border: 'none',
    backgroundColor: '#2C2C2E',
    color: '#E5E5EA',
    fontSize: 11,
    fontWeight: 600,
  },
  swatch: {
    width: 32,
    height: 32,
    borderRadius: '50%',
    border: 'none',
    flexShrink: 0,
  },
};
