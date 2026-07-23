<template>
	<view class="detail">
		<up-navbar title="" bg-color="#00000000" :autoBack="true" left-icon-color="#fff" />
		<view class="d-background">
			<image :src="details.dt.img" mode="aspectFill"></image>
			<view class="d-content">
				<view class="j-con">
					<view class="d-title">
						<text class="d-title-content">{{details.dt.title}}</text>
						<up-tag text="5A景区" size="mini" shape="circle"></up-tag>
					</view>
					<view class="d-introduction">
						<view class="d-introduction-content">景区介绍：</view>
						<view class="d-introduction-main">{{details.dt.introduce}}</view>
					</view>
					<view class="d-outTime">
						<view class="d-outTime-title">
							<text class="d-outTime-content">开放时间：</text>
							<text class="d-outTime-time">{{details.dt.times}}</text>
						</view>
					</view>
					<view class="d-travel">
						<view class="d-travel-title">游玩推荐</view>
						<view class="d-travel-project d-outTime-title">
							<view class="item" v-for="(item,index) in projectList" :key="item.id" @click="goLine(item)">
								<image :src="item.url" mode="aspectFill"></image>
								<view class="topFixed">
									{{item.tag}}
								</view>
								<view class="infos">
									<view class="tit">{{item.title}}</view>
									<view class="desc">
										<up-icon name="map" color="#9c9c9c" size="16"></up-icon>
										<text class="text">{{item.desc}}</text>
									</view>
								</view>
							</view>
						</view>
					</view>
				</view>
			</view>
		</view>


	</view>
</template>

<script setup>
	import {
		onLoad
	} from '@dcloudio/uni-app'
	import {
		ref
	} from 'vue';
	import {
		detailProject
	} from '../../api/api';
	const details = ref({
		dt: ''
	})
	const projectList = ref([])
	onLoad((opt) => {
		detailProject().then(res => {
			projectList.value = res
		})
		console.log(JSON.parse(decodeURIComponent(opt.item)))
		details.value.dt = JSON.parse(decodeURIComponent(opt.item))
	})
	const goLine = (item) => {
		uni.navigateTo({
			url: `/pages/line/line?id=${item.id}`
		})
	}
</script>

<style lang="scss">
	.detail {
		background-color: #f5f5f5;

		.d-background {
			image {
				width: 100%;
				height: 600rpx;

			}

			.d-content {
				width: 100%;
				height: 700rpx;
				margin-top: -40rpx;
				background-color: #fff;
				padding: 35rpx 30rpx;
				box-sizing: border-box;
				border-radius: 0 30rpx;
				position: relative;
				z-index: 9;

				.j-con {
					margin-bottom: 30rpx;

				}
			}
		}
	}

	.d-title {
		display: flex;
		font-size: 36rpx;
		font-weight: 700;
		color: #111;
		margin-bottom: 30rpx;

		.d-title-content {
			margin-right: 7px;
			font-size: 17px;
		}
	}

	.d-introduction {

		.d-introduction-content {
			font-weight: 700;
			font-size: 14px;
		}

		.d-introduction-main {
			font-size: 26rpx;
			color: #8a8a8a;
			line-height: 40rpx;
		}
	}

	.d-outTime {
		margin-top: 20rpx;

		.d-outTime-content {
			font-weight: 700;
			font-size: 14px;
		}

		.d-outTime-time {
			font-size: 26rpx;
			color: #8a8a8a;
			line-height: 40rpx;
		}
	}

	.d-travel {
		margin-top: 20rpx;

		.d-travel-title {
			font-size: 34rpx;
			font-weight: 700;
		}
	}

	.d-travel-project {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		margin-top: 20rpx;

		.item {
			position: relative;
			width: 48%;
			box-shadow: 1px 2px 3px #e5e5e5;
			border-top-left-radius: 20rpx;
			border-top-right-radius: 20rpx;
			overflow: hidden;

			.topFixed {
				position: absolute;
				top: 0;
				left: 0;
				border-top-left-radius: 20rpx;
				border-bottom-right-radius: 20rpx;
				background-color: #ffaa7f;
				color: #fff;
				text-align: center;
				font-size: 22rpx;
				padding: 5rpx 20rpx;
				box-sizing: border-box;

			}

			image {
				width: 100%;
				height: 200rpx;
			}

			.infos {
				padding: 10rpx 15rpx;

				.tit {
					font-size: 28rpx;
					font-weight: 700;
					color: #111;
					margin-bottom: 15rpx;
					text-overflow: ellipsis;
				}

				.desc {
					display: flex;
					justify-content: flex-start;
					align-items: center;

					.text {
						font-size: 26rpx;
						color: #8a8a8a;
					}
				}
			}
		}
	}
</style>
