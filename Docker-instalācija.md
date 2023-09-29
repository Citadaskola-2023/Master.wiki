# Kā palaist Dockeri uz PHPStorm
https://www.jetbrains.com/help/phpstorm/docker.html


# Troubleshooting

## User pievienošana pie Docker grupas 
0. [Stack Overflow variants](https://stackoverflow.com/a/63290821/521540)

1. Atvērt "Datora pārvaldība"
<img width="320" alt="image" src="https://github.com/Citadaskola-2023/Master/assets/8157701/762a3b74-181b-41fe-aab5-f29b4776975b">

2. Users > Skolnieks > Properties > Member Of > Add > type: `docker-users` > click "Pārbaudīt nosaukumu" > Apply & OK  
<img width="320" alt="image" src="https://github.com/Citadaskola-2023/Master/assets/8157701/2a4585ab-17ae-4844-b824-c2b1783fee3a">

3. Log out & log in

## WSL Update
Nav nepieciešams speciāli instalēt WSL. WSL nāk kopā ar Docker instalāciju.

1. Atver "Windows powershell"
2. izpildi `wsl --update`