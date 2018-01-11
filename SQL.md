 SQL3

Exercício de joins

 a) Exibir os nomes de todos os filmes e denominações de suas respectivas categorias;

	select nom_filme, den_categoria from filme f
        inner join categoria c on f.cod_categoria = c.cod_categoria;

b) Listar todos os filmes que dispõem de mídias em formato Digital;

    	select nom_filme, den_tip_midia from filme f 
	inner join midia_filme m on f.cod_filme = m.cod_filme 
	inner join tipo_midia t on  m.cod_tip_midia =  t.cod_tip_midia  
	where den_tip_midia ='Digital';
	   

	
c) Exibir os nomes dos filmes e respectivos gêneros (denominações!), para os filmes da categoria Catálogo e que foram dirigidos por Stephen King;
    
    select nom_filme, den_genero from filme f 
     inner join genero g on f.cod_genero = g.cod_genero 
    inner join categoria c on f.cod_categoria = c.cod_categoria 
    where c.den_categoria ='Catalago' or f.nom_diretor = 'Stephen King';

d) Consultar quais gêneros (i.e., as denominações) dispõem de filmes em mídias no formato VHS;
    
  select den_genero, den_tip_midia from genero g 
 inner join filme f on g.cod_genero = f.cod_genero 
 inner join midia_filme m on m.cod_filme = f.cod_filme 
 inner join tipo_midia t on m.cod_tip_midia = t.cod_tip_midia
 where den_tip_midia ='VHS';


e) Elaborar uma consulta para exibir, para todos os atores, os nomes dos filmes nos quais eles atuaram (i.e., nome do ator e nome do filme)

select nom_ator, nom_filme from filme f 
inner join elenco e on f.cod_filme = e.cod_filme
inner join ator a on e.cod_ator = a.cod_ator;



select p.den_produto, c.den_categoria, u.des_unidade from produto p 
inner join categoria c on p.cod_categoria = c.cod_categoria 
inner join unidade u on p.cod_unidade = u.cod_unidade order by p.den_produto;




select * from locacao where dat_locacao between '2003-01-01' and '2012-01-01';


select month(dat_devolucao), year(dat_devolucao), sum(val_locacao) from item_locacao group by month(dat_devolucao), year(dat_devolucao) order by year(dat_devolucao), month(dat_devolucao);


 

create table paciente( 
num_cpf_paciente integer primary key, 
cod_convenio integer not null,
foreing key (cod_convenio)  refences convenio(cod_convenio)
);


select den_categoria, count(qtd_estoque) as qtd  from categoria c inner join categoria c on p.cod_categoria = c.cod_categoria group by den_categoria;