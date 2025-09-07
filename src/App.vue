<script setup lang="ts">
import { Application, Assets, Container, Text, Sprite, Graphics } from 'pixi.js'
import { manifest } from './manifest.ts'
const app = new Application()
await app.init({
  background: '#1099bb',
  width: 800,
  height: 600,
  resizeTo: window,
  backgroundAlpha: 0.3,
})
document.body.appendChild(app.canvas)
await Assets.init({ manifest })
const loadBundle = await Assets.loadBundle('main')
// const logo = await Assets.load(loadBundle)
const sprite = new Sprite(loadBundle.logo)
sprite.anchor.set(0.5)
// 注释：此处原代码被注释，若需设置精灵的旋转中心点可取消注释
// `sprite.pivot.set(0.5)` 用于设置精灵的旋转中心点。`pivot` 定义了精灵围绕旋转的点，
// 传入参数 `0.5` 会将旋转中心点的 x 和 y 坐标都设置为 0.5。不过通常 `pivot` 接收的是像素值，
// 此处若想设置相对于精灵尺寸比例的中心点，应该使用 `sprite.pivot.set(sprite.width * 0.5, sprite.height * 0.5)`。
// 当前代码被注释，若需设置旋转中心点可取消注释或修改后使用。
//sprite.pivot.set(0.5)
// 注释：将精灵的 x 坐标设置为屏幕宽度的一半，使其水平居中
sprite.x = app.screen.width / 2
sprite.y = app.screen.height / 2
app.stage.addChild(sprite)

// // 创建自定义按钮
// const buttonBackground = new Graphics()
// buttonBackground.beginFill(0x646cff)
// buttonBackground.drawRoundedRect(0, 0, 150, 50, 10)
// buttonBackground.endFill()

// const buttonText = new Text('Click me', {
//   fontSize: 24,
//   fill: 0xFFFFFF,
// })
// buttonText.anchor.set(0.5)
// buttonText.x = 75
// buttonText.y = 25

// 创建自定义文本输入框
const inputContainer = new Container()

// // 输入框背景
const inputBg =
  new Graphics()
  .rect(0, 0, 300, 40)
  .fill(0xFFFFFF)
// inputBg.beginFill(0xFFFFFF)
// inputBg.drawRect(0, 0, 300, 40)
// inputBg.endFill()
// inputBg.lineStyle(2, 0x000000)

// 输入文本
// let inputText = new Text('', {
//   fontSize: 18,
//   fill: 0x000000,
// })
// inputText.x = 10
// inputText.y = 10

// 占位文本
// const placeholder = new Text('请输入文本...', {
//   fontSize: 18,
//   fill: 0xCCCCCC,
// })
// placeholder.x = 10
// placeholder.y = 10

// 光标
// const cursor = new Graphics()
// cursor.beginFill(0x000000)
// cursor.drawRect(0, 0, 2, 20)
// cursor.endFill()
// cursor.x = inputText.width + 10
// cursor.y = 10
// cursor.visible = false

// // 添加到容器
inputContainer.addChild(inputBg)
// inputContainer.addChild(placeholder)
// inputContainer.addChild(inputText)
// inputContainer.addChild(cursor)

// 设置位置
// inputContainer.x = app.screen.width / 2 - 150
// inputContainer.y = app.screen.height / 2 + 120

// // 设置交互
// inputContainer.interactive = true

// // 处理输入
// let isEditing = false
// let currentText = ''

// // 创建隐藏的HTML输入元素
// const htmlInput = document.createElement('input')
// htmlInput.type = 'text'
// htmlInput.style.position = 'absolute'
// htmlInput.style.left = '-9999px'
// htmlInput.style.top = '-9999px'
// htmlInput.style.width = '300px'
// htmlInput.style.fontSize = '18px'
// document.body.appendChild(htmlInput)

// // 输入框交互事件
// inputContainer.on('pointertap', () => {
//   isEditing = true
//   cursor.visible = true
//   placeholder.visible = currentText === ''
//   htmlInput.value = currentText
//   htmlInput.focus()
// })

// // 监听HTML输入事件
// htmlInput.addEventListener('input', () => {
//   currentText = htmlInput.value
//   inputText.text = currentText
//   cursor.x = inputText.width + 10
//   placeholder.visible = currentText === ''
//   console.log('输入内容:', currentText)
// })

// // 监听失去焦点
// htmlInput.addEventListener('blur', () => {
//   isEditing = false
//   cursor.visible = false
//   console.log('输入完成:', currentText)
// })

// // 监听键盘事件
// htmlInput.addEventListener('keydown', (e) => {
//   if (e.key === 'Enter') {
//     htmlInput.blur()
//   }
// })

// // 光标闪烁动画
// let cursorBlink = 0
// app.ticker.add((ticker) => {
//   if (isEditing) {
//     cursorBlink += ticker.deltaTime
//     if (cursorBlink > 300) {
//       cursor.visible = !cursor.visible
//       cursorBlink = 0
//     }
//   }
// })

app.stage.addChild(inputContainer)

app.ticker.add((ticker) => {
  console.log(ticker)
// `ticker.deltaTime` 是 PixiJS 中 `Ticker` 实例的一个属性，代表从上一帧到当前帧所经过的时间与目标帧时间的比例。
// 通常用于使动画在不同帧率下保持一致的速度。乘以这个值可以让精灵的旋转速度在不同帧率下表现一致。
  sprite.rotation += 0.01 * ticker.deltaTime
})

</script>

<template>

</template>

<style scoped>

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
