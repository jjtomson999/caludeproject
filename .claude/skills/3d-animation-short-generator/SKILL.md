---
name: 3d-animation-short-generator
description: 短い3Dアニメーション動画（YouTube ショート、TikTok、Reels 向けの縦型 mp4）をコードで作るときに使う。Remotion と Three.js（React Three Fiber）でシーンを作り、mp4 に書き出す。「3Dアニメーションのショート動画を作って」「3Dの短い動画を作って」と頼まれたときに使う。
---

# 3Dアニメーションのショート動画を作る

このPCは Windows 11 です。コマンドは PowerShell の書き方で書きます。Node.js と ffmpeg を使います。

## 決まりごと

- **初期値**：縦型 1080×1920、30fps、15秒。ユーザーが指定したらそれに従う。
- **頼まれたものだけを作る**：頼まれていない演出（光る効果、パーティクル、BGM、テロップ）は足さない。まず一番シンプルな形で作り、見てもらってから足す。
- **オリジナルだけを作る**：既存の作品のキャラクター、ロゴ、見た目を再現しない。
- **動きはフレーム番号から決める**：`useCurrentFrame()` の値だけで位置や回転を計算する。`useFrame`、`Date.now()`、`Math.random()` は使わない（書き出すたびに結果が変わるため）。乱数が必要なら Remotion の `random("seed")` を使う。

## 手順

### 1. 内容を決める

ユーザーの依頼から、次の4つを決めて短く示す。足りない部分は初期値で進める。

- 何が映るか（例：回転する立方体、跳ねるボール）
- どう動くか（秒ごとの流れ。例：0〜3秒 登場、3〜12秒 回転、12〜15秒 退場）
- 色・背景
- 長さと縦横比

### 2. プロジェクトを作る

`src\<作品名>\` に Remotion のプロジェクトを作る（作品名は英小文字とハイフン）。

```powershell
cd src
npx -y create-video@latest --blank <作品名>
cd <作品名>
npm install
npx remotion add @remotion/three
npm install three @react-three/fiber @types/three
```

### 3. シーンを書く

`src\Root.tsx` に Composition を登録し、シーンは別ファイル（例：`src\Scene.tsx`）に書く。

```tsx
// src/Root.tsx
import { Composition } from "remotion";
import { Scene } from "./Scene";

export const RemotionRoot = () => (
  <Composition
    id="Short"
    component={Scene}
    durationInFrames={15 * 30}
    fps={30}
    width={1080}
    height={1920}
  />
);
```

```tsx
// src/Scene.tsx
import { ThreeCanvas } from "@remotion/three";
import { AbsoluteFill, interpolate, useCurrentFrame, useVideoConfig } from "remotion";

export const Scene = () => {
  const frame = useCurrentFrame();
  const { width, height, durationInFrames } = useVideoConfig();
  const rotation = (frame / 30) * Math.PI * 0.5; // 1秒で90度
  const scale = interpolate(frame, [0, 20, durationInFrames - 20, durationInFrames], [0, 1, 1, 0], {
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });

  return (
    <AbsoluteFill style={{ backgroundColor: "#101820" }}>
      <ThreeCanvas width={width} height={height} camera={{ position: [0, 0, 6], fov: 50 }}>
        <ambientLight intensity={0.5} />
        <directionalLight position={[3, 5, 5]} intensity={1.2} />
        <mesh rotation={[rotation * 0.6, rotation, 0]} scale={scale}>
          <boxGeometry args={[1.5, 1.5, 1.5]} />
          <meshStandardMaterial color="#f2a65a" />
        </mesh>
      </ThreeCanvas>
    </AbsoluteFill>
  );
};
```

- `ThreeCanvas` には必ず `width` と `height` を渡す。
- 縦型画面では横に広いものがはみ出しやすい。大事なものは画面の中央 80% に収める。

### 4. 型とエラーを確認する

```powershell
npx tsc --noEmit
```

### 5. 書き出す

```powershell
npx remotion render Short out\short.mp4 --gl=angle
```

`--gl=angle` は Windows で Three.js を GPU で描くための指定。失敗したら `--gl=swangle` で試す。

### 6. できた動画を確認する

- `video-reviewer` サブエージェントで `out\short.mp4` を確認する（黒画面、はみ出し、解像度）。
- 少なくとも始まり・真ん中・終わりのコマを実際に画像で見てから「できた」と報告する。

### 7. 引き渡す

- mp4 の保存先（完全なパス）を伝える。
- ユーザーが自分で確認・修正するときのコマンドを伝える：プレビューは `npx remotion studio`、書き出しは手順5のコマンド。
- Remotion Studio など、起動したプロセスはすべて止めてから引き渡す。
- `out\` は Git に入れない（create-video の `.gitignore` に入っていることを確認する）。

## 報告の形（日本語）

最初に結論を1行で書く（例：「15秒の縦型3D動画ができました」）。次に保存先、長さ、解像度を書く。その後、作った内容（何がどう動くか）を短く書く。
