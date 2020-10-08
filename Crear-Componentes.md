Creamos un nuevo componente: Cabecera.vue

# hola

Copiamos:

`<template>`
	<div>
		<b-button variant="danger">Ejemplo</b-button>
	</div>
</template>

<script>
	export default {
	name: 'NobreComponente'
	} 
</script>

Importamos al archivo:
<script>
import NombreComponente from '@/components/NombreComponente.vue'

export default {
	name: 'Home',
	components: {
		NombreComponente
	}
} 
</script>

