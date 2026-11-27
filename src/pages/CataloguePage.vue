<template>
	<q-page class="cat-page">
		<div class="cat-hero q-px-md q-pt-xl q-pb-lg">
			<div class="cat-inner">
				<div class="text-overline text-primary">Australis Space Alliance</div>
				<div class="text-h3 text-bold text-white">What we can make</div>
				<div class="text-subtitle1 text-grey-5 q-mt-sm cat-copy">
					Everything on this page can be made to order: we craft it for you when you ask. {{ craftTime }}.
					Prices are a guide in aUEC and depend on the quality you pick. Join our Discord to place an order.
				</div>
				<q-btn
					class="q-mt-md"
					color="primary"
					icon="fab fa-discord"
					label="Order on Discord"
					href="https://discord.gg/australis"
					target="_blank"
					rel="noopener"
					no-caps
				/>
			</div>
		</div>

		<div class="cat-body q-px-md q-pb-xl">
			<div class="cat-inner">
				<div v-if="loading" class="flex flex-center q-py-xl"><q-spinner color="primary" size="42px" /></div>
				<div v-else-if="errored" class="flex flex-center column q-py-xl q-gutter-sm">
					<div class="text-subtitle1 text-grey-5">Couldn't load the catalogue right now.</div>
					<q-btn flat color="primary" label="Try again" @click="load" />
				</div>
				<template v-else>
					<div class="row q-col-gutter-sm q-mb-sm items-center">
						<div class="col-12 col-sm-4">
							<q-input v-model="search" dense outlined dark clearable placeholder="Search by name or class" debounce="150">
								<template #prepend><q-icon name="search" /></template>
							</q-input>
						</div>
						<div class="col-6 col-sm-4">
							<q-select v-model="typeFilter" dense outlined dark :options="typeOptions" label="Type" />
						</div>
						<div v-if="classOptions.length > 1" class="col-6 col-sm-4">
							<q-select v-model="classFilter" dense outlined dark :options="classOptions" label="Class" />
						</div>
						<div v-if="qualityOptions.length > 1" class="col-6 col-sm-4">
							<q-select v-model="qualityFilter" dense outlined dark :options="qualityOptions" label="Quality" />
						</div>
						<div class="col-6 col-sm-4">
							<q-select v-model="sortBy" dense outlined dark emit-value map-options :options="SORT_OPTIONS" label="Sort" />
						</div>
						<div v-if="anyReady" class="col-12 col-sm-4">
							<q-toggle v-model="readyOnly" dark color="positive" :label="`${READY_LABEL} only`" />
						</div>
					</div>
					<div class="text-caption text-grey-6 q-mb-md">
						<div>{{ filtered.length }} of {{ items.length }} items</div>
						<div v-if="sortBy !== 'default'">
							Sorted by {{ qualityFilter === ANY_QUALITY ? "each item's lowest listed price" : `the ${qualityFilter} price` }}. "Ask us" and unpriced items are last.
						</div>
						<div v-if="anyReady">
							<q-icon name="check_circle" color="positive" /> {{ READY_LABEL }}: we have the materials for that quality. It is still made when you order.
						</div>
					</div>
					<div v-if="filtered.length === 0" class="q-py-lg">
						<div class="text-subtitle1 text-grey-6">Nothing matches those filters.</div>
						<q-btn flat no-caps color="primary" class="q-mt-sm" label="Clear filters" @click="clearFilters" />
					</div>
					<div v-else class="cat-grid">
						<div v-for="(item, index) in visible" :key="item.id" class="cat-card">
							<!-- fixed 16:9 box: the page does not jump while pictures load. No picture = a placeholder in the class colour -->
							<div class="cat-pic q-mb-sm">
								<!-- loading comes before src, so the browser knows a picture is lazy before it has an address to fetch -->
								<img v-if="picOf(item.id)" :loading="index < EAGER_PICTURES ? 'eager' : 'lazy'" decoding="async" width="600" height="338" :alt="item.name" :src="`/images/items/${picOf(item.id)}.webp`" @error="broken.add(picOf(item.id))" />
								<div v-else :class="['cat-nopic', `bg-${CLASS_COLOUR[item.class || ''] || TYPE_COLOUR[item.type] || 'blue-grey-9'}`]">
									<div class="cat-initial">{{ item.name.charAt(0).toUpperCase() }}</div>
									<div class="row items-center q-gutter-x-xs">
										<q-icon :name="TYPE_ICON[item.type] || 'inventory_2'" size="18px" />
										<span>{{ item.class || item.sub || item.type }}</span>
									</div>
									<small>Picture coming</small>
								</div>
								<div v-if="isFallback(item.id)" class="cat-picnote">Standard colour shown</div>
							</div>
							<div class="text-subtitle1 text-bold cat-name">{{ item.name }}</div>
							<div class="text-caption text-grey-6">
								{{ [item.type, item.sub, item.size ? `Size ${item.size}` : "", item.class ? "" : item.grade ? `Grade ${item.grade}` : ""].filter(Boolean).join(" · ") }}
							</div>
							<div v-if="readyTiers(item).length" class="q-mt-xs">
								<q-badge color="positive" :label="READY_LABEL" />
							</div>
							<div v-if="item.class" class="q-mt-xs">
								<q-badge :color="CLASS_COLOUR[item.class] || 'grey-8'" :label="item.class" class="q-mr-xs" />
								<q-badge outline color="grey-5" :label="`Grade ${item.gradeLetter}`" />
								<div class="text-caption text-grey-6 q-mt-xs">{{ CLASS_HELP[item.class] }}</div>
							</div>
							<div class="cat-tiers q-mt-sm">
								<div v-for="t in item.tiers" :key="t.label" :class="['cat-tier row justify-between', { 'cat-tier--picked': t.label === qualityFilter }]">
									<span class="text-grey-5">{{ t.label }}<q-icon v-if="t.canMakeNow" name="check_circle" color="positive" class="q-ml-xs" role="img" aria-hidden="false" :aria-label="READY_LABEL" /></span>
									<span class="text-bold">{{ t.askUs ? "Ask us" : t.price ? `about ${fmt(t.price)} aUEC` : "quote on request" }}</span>
								</div>
							</div>
							<div class="text-caption text-primary q-mt-sm">Made to order</div>
						</div>
					</div>
					<div v-if="visible.length < filtered.length" class="flex flex-center q-mt-lg">
						<q-btn outline color="primary" no-caps :label="`Show more (${filtered.length - visible.length} left)`" @click="shown += 60" />
					</div>
					<div class="text-caption text-grey-7 q-mt-xl">
						Prices are in in-game currency (aUEC) only and are a guide: staff confirm the real price before anything is crafted.
						Item images courtesy of the
						<a href="https://starcitizen.tools" target="_blank" rel="noopener" class="text-grey-5">Star Citizen Wiki</a> community and
						<a href="https://cstone.space" target="_blank" rel="noopener" class="text-grey-5">cstone.space</a>; game content &copy; Cloud Imperium.
						Unofficial Star Citizen fan site, not endorsed by Cloud Imperium Games.
					</div>
				</template>
			</div>
		</div>
	</q-page>
</template>

<script setup lang="ts">
import { ref, reactive, computed, watch, onMounted } from "vue";
import pictureIds from "../data/item-pictures.json";
import pictureFallbacks from "../data/item-picture-fallbacks.json";
defineOptions({ name: "CataloguePage" });
interface ITier {
	q: number;
	label: string;
	price: number | null;
	askUs?: boolean;
	estimate: boolean;
	canMakeNow: boolean;
}
interface IItem {
	id: string;
	name: string;
	type: string;
	sub: string;
	size: string;
	grade: string;
	class?: string; // S108: optional, only parts whose class is confirmed
	gradeLetter?: string; // A to D (A is the best)
	tiers: ITier[];
}
const CATALOGUE_API_URL = "https://asa-ops-bot.australiasspacealliance.workers.dev/public/catalogue";
const items = ref<IItem[]>([]);
const craftTime = ref("Usually quick, up to 3 days");
const loading = ref(true);
const errored = ref(false);
const search = ref<string | null>("");
const typeFilter = ref("All types");
const classFilter = ref("All classes");
const ANY_QUALITY = "Any quality";
const qualityFilter = ref(ANY_QUALITY);
const readyOnly = ref(false);
type SortKey = "default" | "low" | "high";
const sortBy = ref<SortKey>("default");
const SORT_OPTIONS: { label: string; value: SortKey }[] = [
	{ label: "Standard order", value: "default" },
	{ label: "Price: low to high", value: "low" },
	{ label: "Price: high to low", value: "high" },
];
// wording for the feed's canMakeNow flag (set per quality tier): materials in stock, not a pre-made item
const READY_LABEL = "Materials in stock";
// only the first pictures load straight away (a phone shows one or two cards); the rest wait until scrolled near
const EAGER_PICTURES = 2;
// one plain line per class (from CIG's "The Shipyard: Other Ship Items" post)
const CLASS_HELP: Record<string, string> = {
	Civilian: "All-rounder, the most common, fits most jobs.",
	Industrial: "Tough for work ships: steady output, little wear, but loud (high emissions).",
	Military: "The best overall for its job, built for combat, at the cost of emissions and price.",
	Stealth: "Low signature (hard to detect), but gives up some performance.",
	Competition: "Pure speed and performance, but less durable and easy to spot.",
};
const CLASS_COLOUR: Record<string, string> = { Civilian: "blue-grey-7", Industrial: "orange-9", Military: "green-9", Stealth: "deep-purple-7", Competition: "red-8" };
// ids with a picture in public/images/items/<id>.webp; colour variants without one borrow the base item's picture
const PICTURES = new Set<string>((pictureIds as string[]).map(String));
const FALLBACKS = pictureFallbacks as Record<string, string>;
const broken = reactive(new Set<string>());
const picOf = (id: string | number) => {
	const own = PICTURES.has(String(id)) ? String(id) : FALLBACKS[String(id)] || "";
	return broken.has(own) ? "" : own;
};
const isFallback = (id: string | number) => !PICTURES.has(String(id)) && !!picOf(id);
const TYPE_COLOUR: Record<string, string> = { Armor: "indigo-9", "Personal Weapons": "brown-8", "Vehicle Weapons": "red-10", Components: "blue-grey-8", Utility: "teal-9" };
const TYPE_ICON: Record<string, string> = { Armor: "shield", "Personal Weapons": "gps_fixed", "Vehicle Weapons": "rocket_launch", Components: "memory", Utility: "construction" };
const classOptions = computed(() => {
	const c = [...new Set(items.value.map((i) => i.class).filter((x): x is string => !!x))].sort((a, b) => a.localeCompare(b));
	return c.length ? ["All classes", ...c] : [];
});
const shown = ref(60);
// small types (under 10 items) are grouped under "Other" so the type list stays short
const SMALL = 10;
const typeCounts = computed(() => items.value.reduce((m: Record<string, number>, i) => ((m[i.type] = (m[i.type] || 0) + 1), m), {}));
const groupOf = (i: IItem) => ((typeCounts.value[i.type] || 0) < SMALL ? "Other" : i.type);
const typeOptions = computed(() => {
	const g = [...new Set(items.value.map(groupOf))].sort((a, b) => (a === "Other" ? 1 : b === "Other" ? -1 : a.localeCompare(b)));
	return ["All types", ...g];
});
// the tiers the quality filter is looking at: the picked one, or all of them
const pickedTiers = (i: IItem) => (qualityFilter.value === ANY_QUALITY ? i.tiers : i.tiers.filter((t) => t.label === qualityFilter.value));
const isListed = (t: ITier) => !!(t.price || t.askUs);
const readyTiers = (i: IItem) => pickedTiers(i).filter((t) => t.canMakeNow === true);
// lowest shown price in the picked tiers; null = nothing to sort on ("Ask us" or unpriced)
const sortPrice = (i: IItem) => {
	const p = pickedTiers(i).flatMap((t) => (!t.askUs && t.price ? [t.price] : []));
	return p.length ? Math.min(...p) : null;
};
// qualities that at least one item lists with a price or "Ask us"
const qualityOptions = computed(() => {
	const m = new Map<string, number>();
	for (const i of items.value) for (const t of i.tiers) if (isListed(t)) m.set(t.label, t.q);
	const q = [...m].sort((a, b) => a[1] - b[1]).map(([label]) => label);
	return q.length ? [ANY_QUALITY, ...q] : [];
});
const anyReady = computed(() => items.value.some((i) => i.tiers.some((t) => t.canMakeNow === true)));
const filtered = computed(() => {
	const q = (search.value ?? "").toLowerCase().replace(/[^a-z0-9]/g, "");
	const list = items.value.filter(
		(i) =>
			(typeFilter.value === "All types" || groupOf(i) === typeFilter.value) &&
			(classFilter.value === "All classes" || i.class === classFilter.value) &&
			(qualityFilter.value === ANY_QUALITY || pickedTiers(i).some(isListed)) &&
			(!readyOnly.value || readyTiers(i).length > 0) &&
			(!q || `${i.name}${i.type}${i.sub}${i.class ?? ""}`.toLowerCase().replace(/[^a-z0-9]/g, "").includes(q))
	);
	if (sortBy.value === "default") return list;
	const dir = sortBy.value === "low" ? 1 : -1;
	// filter() made a copy, so sorting it leaves the feed order alone; ties keep that order
	return list.sort((a, b) => {
		const x = sortPrice(a);
		const y = sortPrice(b);
		if (x === null || y === null) return Number(x === null) - Number(y === null);
		return (x - y) * dir;
	});
});
const visible = computed(() => filtered.value.slice(0, shown.value));
watch([search, typeFilter, classFilter, qualityFilter, readyOnly, sortBy], () => (shown.value = 60));
function clearFilters() {
	search.value = "";
	typeFilter.value = "All types";
	classFilter.value = "All classes";
	qualityFilter.value = ANY_QUALITY;
	readyOnly.value = false;
}
const fmt = (n: number) => n.toLocaleString("en-AU");
async function load() {
	loading.value = true;
	errored.value = false;
	try {
		const res = await fetch(CATALOGUE_API_URL);
		if (!res.ok) throw new Error(`catalogue fetch failed: ${res.status}`);
		const data = await res.json();
		// only items with at least one priced (or ask-us) tier are shown; unpriced ones join automatically once they have a price
		items.value = (Array.isArray(data.items) ? (data.items as IItem[]) : []).filter((i) => (i.tiers || []).some((t) => t.price || t.askUs));
		if (data.craftTime) craftTime.value = data.craftTime;
	} catch (err) {
		console.warn("[CataloguePage] couldn't load catalogue", err);
		errored.value = true;
	} finally {
		loading.value = false;
	}
}
onMounted(load);
</script>

<style lang="scss" scoped>
.cat-page {
	background-color: $dark-page;
}
.cat-hero {
	background: linear-gradient(180deg, rgba(25, 118, 210, 0.12) 0%, rgba(18, 18, 18, 0) 100%);
	border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}
.cat-inner {
	max-width: 1100px;
	margin: 0 auto;
}
.cat-copy {
	max-width: 680px;
}
.cat-grid {
	display: grid;
	grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
	gap: 16px;
}
.cat-pic {
	position: relative;
	aspect-ratio: 16 / 9;
	border-radius: 8px;
	overflow: hidden;
	background: #0e0e11;
	img {
		width: 100%;
		height: 100%;
		object-fit: contain;
		display: block;
	}
}
.cat-nopic {
	width: 100%;
	height: 100%;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	font-weight: 600;
	color: #fff;
	small {
		font-weight: 400;
		opacity: 0.75;
	}
}
.cat-initial {
	font-size: 44px;
	line-height: 1.1;
}
.cat-picnote {
	position: absolute;
	right: 6px;
	bottom: 4px;
	font-size: 11px;
	color: #bbb;
	background: rgba(0, 0, 0, 0.6);
	border-radius: 4px;
	padding: 1px 6px;
}
.cat-card {
	background-color: #1a1a1e;
	border: 1px solid rgba(255, 255, 255, 0.07);
	border-radius: 10px;
	padding: 14px 16px 16px;
}
.cat-tier {
	font-size: 0.85rem;
	padding: 2px 0;
}
.cat-tier--picked {
	background: rgba(25, 118, 210, 0.25);
	border-radius: 4px;
	margin: 0 -6px;
	padding: 2px 6px;
}
.cat-name {
	min-width: 0;
	overflow-wrap: anywhere;
}
// phones: a shorter top section, so the first item shows without a long scroll
@media (max-width: 599px) {
	.cat-hero {
		padding-top: 12px !important;
		padding-bottom: 12px !important;
		.text-h3 {
			font-size: 28px;
			line-height: 1.2;
		}
		.cat-copy {
			font-size: 14px;
			line-height: 1.4;
			margin-top: 4px !important;
		}
		.q-btn {
			margin-top: 10px !important;
		}
	}
	.cat-body {
		padding-top: 12px;
	}
}
</style>
