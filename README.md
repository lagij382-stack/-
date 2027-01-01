#<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>DZ Driving Simulator v3 - النسخة الكاملة</title>
    <style>
        body { margin: 0; overflow: hidden; background: #111; font-family: 'Segoe UI', Tahoma, sans-serif; color: white; }
        #hud {
            position: absolute; top: 12px; right: 12px; left: 12px;
            display: flex; justify-content: space-between; pointer-events: none; z-index: 10;
        }
        .panel {
            background: rgba(0, 0, 0, 0.78); padding: 10px 16px; border-radius: 10px;
            border: 1px solid rgba(255, 255, 255, 0.22); backdrop-filter: blur(6px);
        }
        .speed { font-size: 28px; font-weight: bold; color: #00ff88; }
        .gear { font-size: 22px; font-weight: bold; color: #ffaa00; margin-right: 10px; }
        .money { font-size: 16px; color: #ffd700; }
        .mission-box {
            position: absolute; top: 132px; right: 12px; background: rgba(0, 60, 120, 0.85);
            padding: 10px 14px; border-radius: 8px; border: 1px solid #55ccff; font-size: 13px; z-index: 10;
            max-width: 260px;
        }
        .top-btns {
            position: absolute; top: 12px; left: 50%; transform: translateX(-50%);
            display: flex; gap: 6px; flex-wrap: wrap; justify-content: center; z-index: 20; max-width: 56%;
        }
        button {
            background: rgba(255, 255, 255, 0.16); border: 1px solid rgba(255,255,255,0.35);
            color: white; font-size: 12px; padding: 7px 11px; border-radius: 8px;
            backdrop-filter: blur(4px); cursor: pointer;
        }
        button:hover { background: rgba(0, 255, 136, 0.4); }
        #garage-modal {
            display: none; position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
            background: rgba(12, 14, 20, 0.96); border: 2px solid #00ff88; border-radius: 14px;
            padding: 20px; width: 330px; max-width: 92%; z-index: 100; text-align: center;
        }
        #garage-modal h3 { margin-top: 0; color: #00ff88; }
        .garage-section { margin: 12px 0; border-top: 1px solid #333; padding-top: 10px; }
        .color-btn { width: 28px; height: 28px; border-radius: 50%; display: inline-block; margin: 4px; cursor: pointer; border: 2px solid #fff; }
        #controls-info {
            position: absolute; bottom: 12px; right: 12px; background: rgba(0,0,0,0.68);
            padding: 8px 12px; border-radius: 8px; font-size: 11
 -
