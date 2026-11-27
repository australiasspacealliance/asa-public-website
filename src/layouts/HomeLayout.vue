<template>
	<q-layout view="lHh Lpr lFf">
		<q-header class="site-header bg-black flex justify-center row items-center">
			<q-space />

			<div class="menu-row" style="display: flex; justify-content: space-between; align-items: center">
				<template v-for="(item, index) in menuItems" :key="index">
					<q-btn
						v-if="!item.subMenu"
						flat
						:label="item.label"
						:icon="item.icon"
						:to="item.route"
						:href="item.externalLink"
						:target="item.externalLink ? '_blank' : undefined"
					/>
					<q-btn-dropdown v-else flat :label="item.label" :icon="item.icon">
						<q-list>
							<q-item
								v-for="(subItem, subIndex) in item.subMenu"
								:key="subIndex"
								:to="subItem.route"
								:href="subItem.externalLink"
								:target="subItem.externalLink ? '_blank' : undefined"
								clickable
								v-close-popup
							>
								<q-item-section>
									{{ subItem.label }}
								</q-item-section>
							</q-item>
						</q-list>
					</q-btn-dropdown>
				</template>
			</div>
		</q-header>

		<q-page-container>
			<router-view />
		</q-page-container>

		<ThemeMusicPlayer />
	</q-layout>
</template>

<script setup lang="ts">
import { ref } from "vue";
import ThemeMusicPlayer from "@/components/ThemeMusicPlayer.vue";

defineOptions({
	name: "HomeLayout",
});

interface ILinkOption {
	label: string;
	icon?: string;
	route?: string;
	externalLink?: string;
	subMenu?: ILinkOption[];
}

const menuItems = ref<ILinkOption[]>([
			{ label: "Home", route: "/" },
			{ label: "Roster", route: "/roster" },
			{ label: "Events", route: "/events" },
			{ label: "What we make", route: "/catalogue" },
			{ label: "Discord", icon: "fab fa-discord", externalLink: "https://discord.gg/australis" },
		]);
</script>

<style lang="scss">
// phones: keep every menu label on one line, centred in the space left of the music button
@media (max-width: 599px) {
	.site-header {
		padding-right: 38px;
		min-height: 32px; // the music button is 30px tall
		.q-space {
			display: none;
		}
	}
	// no icon on phones: it makes room for the music button
	.menu-row .q-btn .q-icon {
		display: none;
	}
	.menu-row .q-btn {
		padding: 4px 6px;
		font-size: 12px;
		white-space: nowrap;
	}
	.menu-row .q-btn .q-btn__content {
		flex-wrap: nowrap;
	}
}

@media (max-width: 359px) {
	.menu-row .q-btn {
		padding: 4px 3px;
		font-size: 11px;
	}
}

html {
	scroll-behavior: smooth;
}
</style>
