---
name: 3d-long-video-with-bgm
description: 長めの3Dアニメーション動画（1分以上、YouTube 向けの横型 mp4 など）に BGM を付けて作るときに使う。Remotion と Three.js（React Three Fiber）で複数のシーンをつなぎ、BGM のフェードと音量をそろえて書き出す。「長めの3D動画を作って」「3D動画に BGM を付けて」と頼まれたときに使う。15秒前後の縦型ショートなら 3d-animation-short-generator を使う。
---

# 長めの3D動画を BGM 付きで作る

このPCは Windows 11 です。コマンドは PowerShell の書き方で書きます。Node.js と ffmpeg / ffprobe を使います。

## 決まりごと

- **初期値**：横型 1920×1080、30fps、60秒。ユーザーが指定したら（縦型、3分など）それに従う。
- **頼まれたものだけを作る**：頼まれていない演出（光る効果、パーティクル、テロップ、シーン切り替えの特殊効果、効果音）は足さない。
- **オリジナルだけを作る**：既存の作品のキャラクター、ロゴ、見た目を再現しない。
- **動きはフレーム番号から決める**：`useCurrentFrame()` の値だけで計算する。`useFrame`、`Date.now()`、`Math.random()` は使わない。乱数は Remotion の `random("seed")` を使う。
- **BGM は使ってよい音源だけ**：ユーザーが用意したファイル、またはユーザーが使用を了承した音源だけを使う。市販の曲や YouTube 上の曲をダウンロードして使わない。

## 手順

### 1. 構成を決める

次の内容を決めて、表で短く示す。足りない部分は初期値で進める。

| シーン | 秒数 | 何が映るか・どう動くか |
|---|---|---|
| 1. intro | 8 | 例：タイトル代わりの立方体が現れる |
| 2. main | 44 | 例：カメラが周りを回る |
| 3. outro | 8 | 例：全体が小さくなって消える |

あわせて、長さ・縦横比・BGM のファイルを確認する。

### 2. BGM を用意する

- ユーザーから BGM ファイル（mp3 / wav / m4a）のパスを受け取る。
- ファイルがないときは、次の選択肢をユーザーに示して選んでもらう。勝手に有料の生成を始めない。
  - 自分で用意する（例：YouTube オーディオライブラリなど、利用条件を確認できるフリー音源）
  - AI で作曲する（Suno、Higgsfield など。クレジットや料金がかかるので、始める前に必ず了承を得る）
  - BGM なしで先に映像だけ作る
- 長さを調べる。

  ```powershell
  ffprobe -v error -show_entries format=duration -of default=nw=1:nk=1 "BGMのパス"
  ```

### 3. プロジェクトを作る

`src\<作品名>\` に Remotion のプロジェクトを作る（作品名は英小文字とハイフン）。

```powershell
cd src
npx -y create-video@latest --blank <作品名>
cd <作品名>
npm install
npx remotion add @remotion/three
npm install three @react-three/fiber @types/three
```

BGM は `public\bgm.mp3` にコピーする（元のファイルは動かさない）。

### 4. シーンを分けて書く

シーンごとにファイルを分け（`src\scenes\Intro.tsx` など）、一覧で秒数を管理する。合計の長さは一覧から計算する。

```tsx
// src/scenes.ts
import { Intro } from "./scenes/Intro";
import { Main } from "./scenes/Main";
import { Outro } from "./scenes/Outro";

export const FPS = 30;
export const SCENES = [
  { id: "intro", seconds: 8, component: Intro },
  { id: "main", seconds: 44, component: Main },
  { id: "outro", seconds: 8, component: Outro },
];
export const TOTAL_FRAMES = SCENES.reduce((sum, s) => sum + s.seconds * FPS, 0);
```

```tsx
// src/Video.tsx
import { AbsoluteFill, Audio, Series, interpolate, staticFile } from "remotion";
import { FPS, SCENES, TOTAL_FRAMES } from "./scenes";

const FADE = 2 * FPS; // BGM のフェードイン・アウト 2秒

export const Video = () => (
  <AbsoluteFill style={{ backgroundColor: "#101820" }}>
    <Series>
      {SCENES.map((s) => (
        <Series.Sequence key={s.id} durationInFrames={s.seconds * FPS}>
          <s.component />
        </Series.Sequence>
      ))}
    </Series>
    <Audio
      src={staticFile("bgm.mp3")}
      loop
      volume={(f) =>
        interpolate(f, [0, FADE, TOTAL_FRAMES - FADE, TOTAL_FRAMES], [0, 0.8, 0.8, 0], {
          extrapolateLeft: "clamp",
          extrapolateRight: "clamp",
        })
      }
    />
  </AbsoluteFill>
);
```

```tsx
// src/Root.tsx
import { Composition } from "remotion";
import { Video } from "./Video";
import { FPS, TOTAL_FRAMES } from "./scenes";

export const RemotionRoot = () => (
  <Composition id="LongVideo" component={Video} durationInFrames={TOTAL_FRAMES} fps={FPS} width={1920} height={1080} />
);
```

各シーンの中身は `ThreeCanvas`（`@remotion/three`）で書く。`ThreeCanvas` には必ず `width` と `height` を渡す。`useCurrentFrame()` はシーンの頭から 0 で始まる。

- **BGM が動画より短い**：`loop` でくり返す。つなぎ目が目立つときはユーザーに伝える。
- **BGM が動画より長い**：`loop` を外し、最後のフェードアウトで終わらせる。
- **曲の始まりを飛ばしたい**：`<Audio>` に `startFrom={秒 * FPS}` を付ける。

### 5. 少しだけ試し書き出しをして時間を見積もる

長い動画は書き出しに時間がかかる。先に最初の2秒だけ書き出し、かかった時間から全体の時間を見積もってユーザーに伝える。

```powershell
npx tsc --noEmit
Measure-Command { npx remotion render LongVideo out\test.mp4 --gl=angle --frames=0-59 }
```

主なシーンの見た目は、静止画でも確認する。

```powershell
npx remotion still LongVideo out\check-main.png --frame=600 --gl=angle
```

### 6. 全体を書き出す

```powershell
npx remotion render LongVideo out\video.mp4 --gl=angle
```

- `--gl=angle` は Windows で Three.js を GPU で描くための指定。失敗したら `--gl=swangle` で試す。
- 10分以上かかりそうなときはバックグラウンドで実行し、終わったら結果を確認する。
- メモリ不足で落ちるときは `--concurrency=2` のように同時に処理する数を減らす。

### 7. 確認する

- `video-reviewer` サブエージェントで `out\video.mp4` を確認する。特に次の点を見る。
  - 映像：シーンのつなぎ目で黒画面がないか、はみ出しがないか
  - 音声：最初と最後のフェード、途中の無音、音量（目安 -14 LUFS）
- 音量が大きく外れていたら、`<Audio>` の volume の値（0.8）を調整して書き出し直す。
- 少なくとも各シーンの始まり・真ん中、全体の最後のコマを画像で見てから「できた」と報告する。

### 8. 引き渡す

- mp4 の保存先（完全なパス）、長さ、解像度、音量を伝える。
- ユーザーが自分で確認・修正するときのコマンドを伝える：プレビューは `npx remotion studio`、書き出しは手順6のコマンド。
- Remotion Studio など、起動したプロセスはすべて止めてから引き渡す。
- `out\` と `public\` の BGM は Git に入れない（`.gitignore` に `out/` と `public/*.mp3` などがあるか確認する）。BGM は利用条件によって公開できないことがあるため。

## 報告の形（日本語）

最初に結論を1行で書く（例：「60秒の3D動画が BGM 付きでできました」）。次に保存先、長さ、解像度、音量を書く。その後、シーンごとの内容を1行ずつ書く。
