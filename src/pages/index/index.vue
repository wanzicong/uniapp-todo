<template>
	<view class="container">
		<!-- 输入框区域 -->
		<view class="input-section">
			<input
				class="todo-input"
				v-model="newTodo"
				placeholder="添加新的待办事项..."
				confirm-type="done"
				@confirm="addTodo"
			/>
			<button class="add-btn" @click="addTodo">添加</button>
		</view>

		<!-- 统计信息 -->
		<view class="stats">
			<text class="stat-item">总计: {{todos.length}}</text>
			<text class="stat-item">未完成: {{unfinishedCount}}</text>
			<text class="stat-item">已完成: {{finishedCount}}</text>
		</view>

		<!-- 待办列表 -->
		<view class="todo-list">
			<view
				v-for="(item, index) in todos"
				:key="item.id"
				class="todo-item"
				:class="{'completed': item.completed}"
			>
				<view class="todo-content" @click="toggleTodo(index)">
					<view class="checkbox" :class="{'checked': item.completed}">
						<text v-if="item.completed" class="check-icon">✓</text>
					</view>
					<text class="todo-text">{{item.text}}</text>
				</view>
				<view class="todo-actions">
					<text class="delete-btn" @click="deleteTodo(index)">删除</text>
				</view>
			</view>

			<!-- 空状态 -->
			<view v-if="todos.length === 0" class="empty-state">
				<text class="empty-icon">📝</text>
				<text class="empty-text">暂无待办事项</text>
				<text class="empty-hint">点击上方添加按钮创建新的待办</text>
			</view>
		</view>

		<!-- 清空已完成按钮 -->
		<view v-if="finishedCount > 0" class="bottom-actions">
			<button class="clear-btn" @click="clearCompleted">清空已完成 ({{finishedCount}})</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				newTodo: '',
				todos: []
			}
		},
		computed: {
			unfinishedCount() {
				return this.todos.filter(item => !item.completed).length
			},
			finishedCount() {
				return this.todos.filter(item => item.completed).length
			}
		},
		onLoad() {
			this.loadTodos()
		},
		methods: {
			// 添加待办
			addTodo() {
				if (this.newTodo.trim() === '') {
					uni.showToast({
						title: '请输入待办内容',
						icon: 'none'
					})
					return
				}

				const todo = {
					id: Date.now(),
					text: this.newTodo.trim(),
					completed: false,
					createTime: new Date().toLocaleString()
				}

				this.todos.unshift(todo)
				this.newTodo = ''
				this.saveTodos()

				uni.showToast({
					title: '添加成功',
					icon: 'success',
					duration: 1000
				})
			},

			// 切换完成状态
			toggleTodo(index) {
				this.todos[index].completed = !this.todos[index].completed
				this.saveTodos()
			},

			// 删除待办
			deleteTodo(index) {
				uni.showModal({
					title: '确认删除',
					content: '确定要删除这条待办吗？',
					success: (res) => {
						if (res.confirm) {
							this.todos.splice(index, 1)
							this.saveTodos()
							uni.showToast({
								title: '删除成功',
								icon: 'success',
								duration: 1000
							})
						}
					}
				})
			},

			// 清空已完成
			clearCompleted() {
				uni.showModal({
					title: '确认清空',
					content: `确定要清空 ${this.finishedCount} 条已完成的待办吗？`,
					success: (res) => {
						if (res.confirm) {
							this.todos = this.todos.filter(item => !item.completed)
							this.saveTodos()
							uni.showToast({
								title: '清空成功',
								icon: 'success',
								duration: 1000
							})
						}
					}
				})
			},

			// 保存到本地存储
			saveTodos() {
				uni.setStorageSync('todos', JSON.stringify(this.todos))
			},

			// 从本地存储加载
			loadTodos() {
				try {
					const data = uni.getStorageSync('todos')
					if (data) {
						this.todos = JSON.parse(data)
					}
				} catch (e) {
					console.error('加载数据失败', e)
				}
			}
		}
	}
</script>

<style scoped>
	.container {
		min-height: 100vh;
		padding: 20rpx;
		padding-bottom: 120rpx;
	}

	/* 输入区域 */
	.input-section {
		display: flex;
		align-items: center;
		background: white;
		border-radius: 16rpx;
		padding: 20rpx;
		margin-bottom: 20rpx;
		box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.08);
	}

	.todo-input {
		flex: 1;
		height: 70rpx;
		padding: 0 20rpx;
		font-size: 28rpx;
		background: #f5f5f5;
		border-radius: 12rpx;
	}

	.add-btn {
		margin-left: 20rpx;
		padding: 0 40rpx;
		height: 70rpx;
		line-height: 70rpx;
		background: #4CAF50;
		color: white;
		border-radius: 12rpx;
		font-size: 28rpx;
		border: none;
	}

	.add-btn::after {
		border: none;
	}

	/* 统计信息 */
	.stats {
		display: flex;
		justify-content: space-around;
		background: white;
		border-radius: 16rpx;
		padding: 30rpx 20rpx;
		margin-bottom: 20rpx;
		box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.08);
	}

	.stat-item {
		font-size: 26rpx;
		color: #666;
	}

	/* 待办列表 */
	.todo-list {
		background: white;
		border-radius: 16rpx;
		overflow: hidden;
		box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.08);
	}

	.todo-item {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 30rpx 20rpx;
		border-bottom: 1rpx solid #f0f0f0;
		transition: all 0.3s;
	}

	.todo-item:last-child {
		border-bottom: none;
	}

	.todo-item.completed {
		opacity: 0.6;
	}

	.todo-content {
		flex: 1;
		display: flex;
		align-items: center;
	}

	.checkbox {
		width: 40rpx;
		height: 40rpx;
		border: 3rpx solid #ddd;
		border-radius: 50%;
		margin-right: 20rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		transition: all 0.3s;
	}

	.checkbox.checked {
		background: #4CAF50;
		border-color: #4CAF50;
	}

	.check-icon {
		color: white;
		font-size: 24rpx;
		font-weight: bold;
	}

	.todo-text {
		flex: 1;
		font-size: 28rpx;
		color: #333;
		word-break: break-all;
	}

	.completed .todo-text {
		text-decoration: line-through;
		color: #999;
	}

	.todo-actions {
		margin-left: 20rpx;
	}

	.delete-btn {
		color: #ff4444;
		font-size: 26rpx;
		padding: 10rpx 20rpx;
	}

	/* 空状态 */
	.empty-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 120rpx 40rpx;
	}

	.empty-icon {
		font-size: 120rpx;
		margin-bottom: 30rpx;
	}

	.empty-text {
		font-size: 32rpx;
		color: #999;
		margin-bottom: 20rpx;
	}

	.empty-hint {
		font-size: 24rpx;
		color: #ccc;
	}

	/* 底部操作 */
	.bottom-actions {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		padding: 20rpx;
		background: white;
		box-shadow: 0 -2rpx 12rpx rgba(0, 0, 0, 0.08);
	}

	.clear-btn {
		width: 100%;
		height: 80rpx;
		line-height: 80rpx;
		background: #ff9800;
		color: white;
		border-radius: 12rpx;
		font-size: 28rpx;
		border: none;
	}

	.clear-btn::after {
		border: none;
	}
</style>
