-- -----------------------------------------------------------------------------------------------------------------------
-- - Update 1: Add missing columns
-- - TABLE public.regimeterapeutico;
-- -Importante: As linhas terapêuticas devem ser actualizadas manualmente através da UI do idart -- -- -- -- Admin )

alter TABLE public.regimeterapeutico add    adult boolean;
update public.regimeterapeutico set adult = TRUE where pediatrico = 'F';
update public.regimeterapeutico set adult = FALSE where pediatrico = 'T';
alter TABLE public.regimeterapeutico add    linhaid integer;
-- todos regimes tp sao primeiras linhas, deve mudar através da UI
update public.regimeterapeutico set linhaid =40323 where linhaid is null 
-- -----------------------------------------------------------------------------------------------------------------------
-- - update 2: Add missing table
-- -Table: public.regimeterapeuticodrugs

CREATE TABLE public.regimeterapeuticodrugs
(
    id integer NOT NULL,
    regimeid integer NOT NULL,
    chemicalid integer NOT NULL,
    CONSTRAINT pk_regimeterapeuticodrugs PRIMARY KEY (id)
)
WITH (
    OIDS = FALSE
)
TABLESPACE pg_default;

ALTER TABLE public.regimeterapeuticodrugs
    OWNER to postgres;
GRANT ALL ON TABLE public.regimeterapeuticodrugs TO postgres;
-- -----------------------------------------------------------------------------------------------------------------------
-- - Update 4: Change clinic name
UPDATE public.clinic set clinicname='CS 1 DE JUNHO' WHERE id = 2;     
UPDATE public.stockcenter SET stockcentername='CS 1 DE JUNHO' WHERE id =42112;
-- -----------------------------------------------------------------------------------------------------------------------
-- -Update 5:  update Provincias (Patient address)
UPDATE public.nationalclinics
	SET province='MAPUTO', district='CIDADE DE MAPUTO', facilityname='CS 1 DE JUNHO'
	WHERE id=25;
-- -----------------------------------------------------------------------------------------------------------------------
-- - Update public.simpledomain: Insert New activation Reason
INSERT INTO public.simpledomain(
	id, description, name, value)
	VALUES (81, '', 'activation_reason', 'Novo Paciente');
-- -----------------------------------------------------------------------------------------------------------------------
-- - Update public.simpledomain: Pharmacy Name
      UPDATE public.simpledomain
	SET value = 'CS 1 DE JUNHO'
	WHERE value = 'CS FORMACAO';
-- -----------------------------------------------------------------------------------------------------------------------