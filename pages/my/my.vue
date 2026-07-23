<template>
	<view class="content">
		<view class="header">
			<view class="set">
				<view class="set-left">
					<uni-icons type="calendar" size="30" color="#fff"></uni-icons>
					<view class="txt">签到</view>
				</view>
				<view class="set-right">
					<uni-icons type="gear" size="30" color="#fff"></uni-icons>
					<uni-icons type="chat" size="30" color="#fff"></uni-icons>
				</view>
			</view>
			<view class="user" @click="login_set">
				<view class="u-top">
					<template v-if="!userInfo.nickName">
						<image src="../../static/tt.jpg" mode="aspectFill"></image>
						<view class="u-title">
							注册/登录
						</view>
					</template>
					<template v-else>
						<image :src="userInfo.avata" mode="aspectFill"></image>
						<view class="u-title">{{userInfo.nickName}}</view>
					</template>
				</view>
				<view class="u-bottom">
					<view class="u-item">
						<view class="num">12</view>
						<view class="u-tit">点赞</view>
					</view>
					<view class="u-item">
						<view class="num">12</view>
						<view class="u-tit">喜欢</view>
					</view>
					<view class="u-item">
						<view class="num">12</view>
						<view class="u-tit">浏览</view>
					</view>
					<view class="u-item">
						<view class="num">12</view>
						<view class="u-tit">收藏</view>
					</view>
				</view>
			</view>
		</view>
		<view class="main">
			<view class="list">
				<uni-list>
					<uni-list-item :show-extra-icon="true" :extra-icon="extraIcon1" showArrow title="个人信息"
						clickable></uni-list-item>
					<uni-list-item :show-extra-icon="true" :extra-icon="extraIcon2" showArrow title="我的购物车"
						clickable></uni-list-item>
					<uni-list-item :show-extra-icon="true" :extra-icon="extraIcon3" showArrow title="用户反馈"
						clickable></uni-list-item>
					<uni-list-item :show-extra-icon="true" :extra-icon="extraIcon4" showArrow title="我的邮件"
						clickable></uni-list-item>
					<uni-list-item :show-extra-icon="true" :extra-icon="extraIcon5" showArrow title="分享有礼"
						clickable></uni-list-item>
				</uni-list>
			</view>
		</view>
		<up-popup :show="show" @close="close" closeable round="20">
			<view class="popup">
				<view class="title">登录授权</view>
				<view class="table">
					<view class="label">用户头像：</view>
					<button class="avatar-get" open-type="chooseAvatar" @chooseavatar="getAvatar">
						<image class="avatar" :src="userInfo.avata"></image>
					</button>
				</view>
				<view class="table">
					<view class="label">用户昵称：</view>
					<input @input="changeName" type="nickname"></input>
				</view>
				<button size="default" type="primary" @click="userSub">确定</button>
			</view>
		</up-popup>
	</view>
</template>

<script setup>
	import {
		ref
	} from 'vue';
	import {
		onLoad
	} from '@dcloudio/uni-app'
	import {
		login,
		getUserInfo
	} from '../../api/api.js'
	const userInfo = ref({
		nickName: '',
		avata: ''
	})
	const extraIcon1 = ref({
		color: '#666666',
		size: '22',
		type: 'auth'
	})
	const extraIcon2 = ref({
		color: '#666666',
		size: '22',
		type: 'cart'
	})
	const extraIcon3 = ref({
		color: '#666666',
		size: '22',
		type: 'chatboxes'
	})
	const extraIcon4 = ref({
		color: '#666666',
		size: '22',
		type: 'email'
	})
	const extraIcon5 = ref({
		color: '#666666',
		size: '22',
		type: 'gift'
	})
	//底部弹出层的默认值
	const show = ref(false)
	onLoad(async () => {
		//本地持久化
		if (uni.getStorageSync('token') && !uni.getStorageSync('userInfo')) {
			const {
				avatarUrl,
				nickName
			} = await getUserInfo()
			userInfo.value.avata = avatarUrl
			userInfo.value.nickName = nickName
		} else if (uni.getStorageSync('token') && uni.getStorageSync('userInfo')) {
			const {
				avata,
				nickName
			} = JSON.parse(uni.getStorageSync('userInfo'))
			userInfo.value.avata = avata
			userInfo.value.nickName = nickName
		}
	})

	const close = () => {
		show.value = false
	}
	const getAvatar = (e) => {
		console.log(e, "获取头像信息")
		userInfo.value.avata = e.detail.avatarUrl
	}
	const changeName = (e) => {
		console.log(e, "获取名称信息")
		userInfo.value.nickName = e.detail.value
	}
	const userSub = () => {
		uni.setStorageSync('userInfo', JSON.stringify(userInfo.value))
		show.value = false
	}
	const login_set = () => {
		uni.showModal({
			title: "温馨提示",
			content: "请先完成微信授权",
			success(res) {
				if (res.confirm) {
					uni.login({
						success: async (data) => {
							console.log(data, "获取code登录凭证")
							const {
								token
							} = await login(data.code)
							uni.setStorageSync('token', token)
							const {
								avatarUrl,
								nickName
							} = await getUserInfo()

							userInfo.value.avata = avatarUrl
							userInfo.value.nickName = nickName
							show.value = true
						}
					})
				}
			},
			fail(err) {
				console.log(err, "授权失败")
			}
		})
	}
</script>

<style lang="scss">
	.content {
		height: 100vh;
		background-color: #f5f5f5;

		.header {
			width: 100%;
			position: relative;
			z-index: 1;
			overflow: hidden;
			padding: 40rpx 20rpx 40rpx;
			box-sizing: border-box;
		}

		.header::after {
			content: "";
			width: 140%;
			height: 200rpx;
			position: absolute;
			top: 0;
			z-index: -1;
			left: -20%;
			background-color: #00aaff;
			border-radius: 0 0 50% 50%;
		}

		.set {
			display: flex;
			justify-content: space-between;
			align-items: center;

			.set-left {
				width: 18%;
				display: flex;
				justify-content: space-between;
				align-items: center;
			}

			.txt {
				color: #fff;
				font-size: 30rpx
			}
		}
	}

	.user {
		margin-top: 35rpx;
		padding: 30rpx;
		box-sizing: border-box;
		height: 280rpx;
		background-color: #fff;
		box-shadow: 1px 10rpx 20rpx #ececec;
		border-radius: 16rpx;

		.u-top {
			display: flex;
			justify-content: flex-start;
			align-items: center;
			margin-bottom: 30rpx;

			image {
				width: 100rpx;
				height: 100rpx;
				border-radius: 50%;
				margin-right: 20rpx;
			}

			.txt {
				font-size: 30rpx;
				font-weight: 700;
				color: #333;
			}
		}

		.u-bottom {
			display: flex;
			justify-content: space-around;
			align-items: center;

			.u-item {
				text-align: center;

				.u-tit {
					color: #757575;
					font-size: 26rpx;
					margin-top: 10rpx;
				}

				.num {
					color: #000;
					font-size: 33rpx;
					font-weight: 700;
				}
			}
		}
	}

	.popup {
		padding: 20rpx;
		border-radius: 20rpx;

		.title {
			font-size: 40rpx;
			margin-bottom: 20rpx;
			text-align: center;
		}

		.table {
			display: flex;
			justify-content: flex-start;
			align-items: center;
			border-bottom: 1px solid #f5f5f5;
			padding: 24rpx 0;
		}

		image {
			width: 70rpx;
			height: 70rpx;
		}

		.avatar-get {
			border: none;
			border-radius: 10rpx;
			width: 70rpx;
			height: 70rpx;
			margin-left: 20rpx;
			padding: 0;
		}
	}

	.list {
		height: 200rpx;
		margin: -10rpx auto 0;
		padding: 20rpx;
		box-sizing: border-box;
		border-radius: 12rpx;
	}
</style>
