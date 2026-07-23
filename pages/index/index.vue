<template>
	<view class="content">
		<view class="search">
			<up-search placeholder="搜索经典" bg-color="#e3e3e3" v-model="keyword" class="search"></up-search>
		</view>
		<up-swiper v-if="bannerList.length" keyName="image" showTitle :list="bannerList" radius="8" :autoplay="true"
			height="160"></up-swiper>
		<up-notice-bar :text="noticeBar" mode="closable"></up-notice-bar>
		<view class="list">
			<up-waterfall v-model="flowList" ref="uWaterfallRef" columns="2">
				<template v-slot:left="{leftList}">
					<view class="home-out" v-for="(item,index) in leftList" :key="item.id" @click="goDetail(item)">
						<up-lazy-load threshold="-450" border-radius="10" :image="item.img"
							:index="index"></up-lazy-load>
						<view class="home-title">
							{{item.title}}
						</view>
						<view class="home-price">
							{{item.times}}
						</view>
						<view class="home-tag">
							<view class="home-tag-owner">
								{{item.tag[0]}}
							</view>
							<view class="home-tag-text">
								{{item.tag[1]}}
							</view>
						</view>
						<view class="isDot" v-if="item.isDot">
							{{item.isDot}}
						</view>
					</view>
				</template>

				<template v-slot:right="{rightList}">
					<view class="home-out" v-for="(item,index) in rightList" :key="item.id">
						<up-lazy-load threshold="-450" border-radius="10" :image="item.img"
							:index="index"></up-lazy-load>
						<view class="home-title">
							{{item.title}}
						</view>
						<view class="home-price">
							{{item.times}}
						</view>
						<view class="home-tag">
							<view class="home-tag-owner">
								{{item.tag[0]}}
							</view>
							<view class="home-tag-text">
								{{item.tag[1]}}
							</view>
						</view>
						<view class="isDot" v-if="item.isDot">
							{{item.isDot}}
						</view>
					</view>
				</template>
			</up-waterfall>
		</view>
		<view class="top" v-if="showTop" @click="toUp">
			<up-icon name="arrow-up" color="#fff" size="28"></up-icon>
		</view>
	</view>
</template>

<script setup>
	import {
		getBanner,
		getHomeList
	} from '../../api/api';
	import {
		onLoad,
		onReachBottom,
		onPageScroll
	} from '@dcloudio/uni-app'
	import {
		ref
	} from 'vue'
	import {
		random,
		guid
	} from '@/uni_modules/uview-plus';
	import cloneDeep from 'lodash.clonedeep'
	const keyword = ref('')
	//轮播图数据
	const bannerList = ref([])
	//公告数据
	const noticeBar = ref('欢迎您的到来~~~，顺便看看逛逛呀，这是我模拟的数据')
	//下拉列表数据
	const flowList = ref([])
	//滚动是否显示
	const showTop = ref(false)
	onLoad(() => {
		getBanner().then(res => {
			console.log(res, 'res')
			bannerList.value = res.bannerList
		})
		getHomeList().then(res => {
			console.log(res, 'getHomeList')
			flowList.value = res
		})
	})
	//模拟后端返回数据
	onReachBottom(() => {
		console.log('到底部')
		setTimeout(() => {
			addRandomDate()
		}, 1000)
	})

	const addRandomDate = () => {
		for (let i = 0; i < 10; i++) {
			let index = random(0, flowList.value.length - 1)
			//深拷贝
			//let item = JSON.parse(JSON.stringify(flowList.value[index]))
			let item = cloneDeep(flowList.value[index])
			item.id = guid()
			flowList.value.push(item)
		}
	}
	onPageScroll((e) => {
		if (e.scrollTop > 600) {
			showTop.value = true
		} else {
			showTop.value = false
		}
	})
	const toUp = () => {
		uni.pageScrollTo({
			scrollTop: 0,
			duration: 300
		})
	}
	const goDetail = (item) => {
		const tem = JSON.stringify(item)
		uni.navigateTo({
			url: `/pages/detail/detail?item=${encodeURIComponent(tem)}`,

		})
	}
</script>
<style>
	page {
		background-color: rgb(240, 240, 240);
	}
</style>
<style lang="scss" scoped>
	.content {
		padding: 20rpx 20rpx;

		.search {
			margin-bottom: 5rpx;
		}

	}

	.list {
		margin: 30rpx 0;

		.home-out {
			margin: 10rpx 10rpx 10rpx 0;
			background-color: #fff;
			border-radius: 16rpx;
			padding: 16rpx;
			position: relative;
		}

		.home-title {
			font-size: 30rpx;
			margin-top: 10rpx;
			color: #303133;
		}

		.home-price {
			font-size: 24rpx;
			color: #777;
			margin-top: 10rpx;
		}

		.home-tag {
			display: flex;
			margin-top: 10rpx;

			.home-tag-owner {
				border: 1px solid rgb(252, 163, 129);
				color: #ffaa00;
				font-size: 20rpx;
				display: flex;
				align-items: center;
				padding: 4rpx 14rpx;
				border-radius: 50rpx;
			}

			.home-tag-text {
				border: 1px solid #00aaff;
				color: #00aaff;
				margin-left: 20rpx;
				border-radius: 50rpx;
				padding: 4rpx 14rpx;
				font-size: 20rpx;
				display: flex;
				align-items: center;
			}
		}

		.isDot {
			position: absolute;
			top: 20rpx;
			right: 20rpx;
			font-size: 24rpx;
			color: #fff;
			line-height: 32rpx;
			background-color: #ff0000;
			text-align: center;
			border-radius: 10rpx;
			padding: 4rpx 10rpx;
		}
	}

	.top {
		position: fixed;
		bottom: 120rpx;
		right: 30rpx;
		background-color: rgb(0, 0, 0, 0.5);
		padding: 20rpx;
		width: 44rpx;
		height: 44rpx;
		border-radius: 40rpx;
		display: flex;
		justify-content: center;
		align-items: center;
	}
</style>
