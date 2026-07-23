<template>
	<view class="link">
		<view class="like-site">
			<view class="like-item" v-for="(item,index) in linkList" :key="item.id">
				<image :src="item.img" mode="aspectFill"></image>
				<view class="topFixed">喜欢</view>
				<view class="infos">
					<view class="tit">{{item.title}}</view>
					<view class="desc">
						<text class="text">{{item.introduce}}</text>
					</view>
				</view>
			</view>
		</view>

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
		likeList
	} from '../../api/api';

	const linkList = ref([])

	onLoad(() => {
		likeList().then(res => {
			console.log(res, '我的喜欢数据内容')
			linkList.value = res
		})
	})
</script>

<style lang="scss">
	.link {
		padding: 20rpx;
		box-sizing: border-box;

		.like-site {
			display: flex;
			justify-content: space-between;
			flex-wrap: wrap;

			.like-item {
				position: relative;
				width: 45%;
				height: 340rpx;
				margin-bottom: 20rpx;
				box-shadow: 1px 2px 3px #e5e5e5;
				border-top-left-radius: 20rpx;
				border-top-right-radius: 20rpx;
				overflow: hidden;

				.topFixed {
					position: absolute;
					top: 0rpx;
					border-top-right-radius: 20rpx;
					background-color: #ff5500;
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
						overflow: hidden;

						text-overflow: ellipsis;
					}

					.desc {
						display: flex;
						justify-content: flex-start;
						align-content: center;

						.text {
							font-size: 26rpx;
							color: #8a8a88;
							overflow: hidden;
							text-overflow: ellipsis;
						}
					}
				}
			}
		}
	}
</style>
