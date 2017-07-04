### Tipos de datos

- thread_pool_t : struct que contiene el thread pool.
- thread_pool_p : puntero a thread_pool_t.

### Crear Thread Pool

    thread_pool_p my_pool;
    unsigned int thread_count = 4;
    create_thread_pool(thread_count, &my_pool);

* La función _create_thread_pool_ retorna -1 si falla y 0 si es exitosa.

### Agregar tareas para ejecutar

	void work(int* n) {
		sleep(1);
		printf("%d\n", *n);
	}

	int main(int argc, char const *argv[])
	{
		thread_pool_p tpool;
		if(create_thread_pool(4, &tpool)) exit(EXIT_FAILURE);
		int a[10] = {1,2,3,4,5,6,7,8,9,10};
		for(int i=0; i < 10; i++) {
			add_job_to_thread_pool((void *)work, &a[i], FREE_NONE, tpool);
		}

		thread_pool_wait(tpool);
		destroy_thread_pool(tpool);
		return 0;
	}

La función _add_job_to_thread_pool_ recibe como argumento un puntero a la función (_work_ en el ejemplo) que el thread debe ejecutar y un puntero de cualquier tipo que será pasado como argumento a la función (_&a[i]_). Si la función necesita más de un argumento, se debe crear un struct con todos los argumentos y pasar un puntero al struct.

	typedef struct arg {
		int a,b,c;
		double *h;
		unsigned int **s;
	} arg;

	void work(arg* n) {
		sleep(1);
		printf("%d\n", n->a*n->b);
	}

	int main(int argc, char const *argv[])
	{
		thread_pool_p tpool;
		if(create_thread_pool(4, &tpool)) exit(EXIT_FAILURE);

		for(int i=0; i < 10; i++) {
			arg* my_args = malloc(sizeof(arg));
			my_args->a = 10;
			my_args->b = i;
			add_job_to_thread_pool((void *)work, my_args, FREE_ARG, tpool);
		}

		thread_pool_wait(tpool);
		destroy_thread_pool(tpool);
		return 0;
	}

El tercer argumento indica como liberar los recursos una vez que el tarea se ha ejecutado. El modo mas seguro es FREE_NONE, que solo libera los recursos del nodo. Como se vé en el ejemplo anterior, en cada iteración se crea una una struct con malloc. Con FREE_ARG se liberan los recursos del struct una vez terminada la ejecución (sólo usar si el argumento se genera con malloc o similar). Lo mismo para FREE_FUNC, si la función se genera en cada iteración con malloc o similar (caso raro). FREE_ALL es equivalente a FREE_ARG+FREE_FUNC.

### Sincronización

La función _thread_pool_wait(thread_pool_p)_ bloquea hasta que se vacíe la cola y todos los threads terminen sus trabajos.

### Consideraciones

No olvidar liberar los recursos del pool con _destroy_thread_pool(thread_pool_p)_ y siempre revisar si _create_thread_pool(unsigned int, thread_pool_p*)_ terminó de forma exitosa antes de continuar con la ejecución.
