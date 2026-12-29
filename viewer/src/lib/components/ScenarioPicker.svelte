<script module lang="ts">
	import { asset } from '$app/paths';
	const scenarios: Map<
		string,
		{
			name: string;
			path: string;
		}
	> = new Map([
		[
			'Baseline',
			{
				name: 'Baseline',
				path: asset('/scenarios/sd3_baseline.buff')
			}
		],
		[
			'API Attack',
			{
				name: 'API Attack',
				path: asset('/scenarios/sd3_api_attack.buff')
			}
		],
		[
			'api-mitigation',
			{
				name: 'API Mitigation',
				path: asset('/scenarios/sd3_api_mitigation.buff')
			}
		],
		[
			'dns-attack',
			{
				name: 'DNS Attack',
				path: asset('/scenarios/sd3_dns_attack.buff')
			}
		],
		[
			'dns-mitigation',
			{
				name: 'DNS Mitigation',
				path: asset('/scenarios/sd3_dns_mitigation.buff')
			}
		]
	]);
</script>

<script lang="ts">
	import { Scenario } from '$lib/scenario';
	type props = { scenario?: Scenario; onscenariochange?: (scenario: Scenario) => void };

	let { scenario = $bindable(), onscenariochange }: props = $props();
</script>

<select
	value={scenario?.path}
	onchange={(e) => {
		const path = e.currentTarget.value;
		const scenario_spec = Array.from(scenarios.values()).find((spec) => spec.path === path);
		if (!scenario_spec) {
			console.error(`Scenario with path ${path} not found`);
			return;
		}
		Scenario.load(scenario_spec.path).then((loaded_scenario) => {
			scenario = loaded_scenario;
			if (onscenariochange) {
				onscenariochange(loaded_scenario);
			}
		});
	}}
>
	{#each scenarios.entries() as [id, spec] (id)}
		<option value={spec.path}>{spec.name}</option>
	{/each}
</select>
