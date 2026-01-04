# Talleres
//My personal work
clear all 

	set seed 12345
	set obs 100
	gen x = runiform()*10
	gen u = rnormal()
	
	gen y_latente= -5 + x + u
	gen y_original = y_latente
	gen y_truncada = y_latente if y_latente > 0
	gen y_censurada = cond(y_latente > 0, y_latente, 0)
	graph box y_original y_truncada y_censurada, ///
    title("Distribuciones de y en los distintos escenarios")
	
	summarize y_original y_censurada y_truncada 
//Si la truncación es desde abajo, entonces la media de la variable truncada es mayor que la media de la original. La truncación reduce la varianza en comparación con la varianza en la distribución no truncada. 
	
	twoway (scatter y_original x, mcolor(blue) msymbol(o)) ///
 (scatter y_truncada x, mcolor(red) msymbol(x)) ///
	(scatter y_censurada x, mcolor(green) msymbol(+)), ///
	legend(label(1 "Original") label(2 "Truncada") label(3 "Censurada")) ///
	title("Comparación de datos originales, truncados y censurados")


	// ESTIMACIÓN MCO
	* 1era estimación MCO datos originales
	reg y_original x
	estimate store MCO1
	* 2da estimación MCO truncada
	reg y_truncada x
	estimate store MCO2_T
	* 3era estimación MCO censurada
	reg y_censurada x
	estimate store MCO3_C
	

	twoway ///
    (scatter y_original x, mcolor(blue%30)) ///
    (lfit y_original x, lcolor(blue) lwidth(medthick)) ///
    (scatter y_truncada x, mcolor(red%30)) ///
    (lfit y_truncada x, lcolor(red) lwidth(medthick)) ///
    (scatter y_censurada x, mcolor(green%30)) ///
    (lfit y_censurada x, lcolor(green) lwidth(medthick)), ///
    legend(order(2 "MCO Original" 4 "MCO Truncado" 6 "MCO Censurado")) ///
    title("Comparación de MCO vs. Datos Truncados/Censurados") ///
    xtitle("x") ytitle("y")
		
	// ESIMACIÓN CENSURADA Y TRUNCADA
	*La censura está a la izquierda en cero, usamos TOBIT
	tobit y_censurada x, ll(0) vce (robust)
	estimates store CENSURADA
	truncreg  y_truncada x, ll(0) vce (robust) 
	estimates store TRUNCAMIENTO

	esttab MCO1 MCO2_T MCO3_C CENSURADA TRUNCAMIENTO, ///
    b(%9.3f) se(%9.3f) stats(N) mtitle ///
    title("Comparación de Estimadores") ///
    coeflabels(x "Coeficiente de x" _cons "Intercepto")
	
	
	
	***********************
	* SIMULACION CON 500 REP
	************************
	clear all
set seed 12345

* Definir programa como r-class
capture program drop simular_modelos
program simular_modelos, rclass
    drop _all
    set obs 100
    
    * Generar datos
    gen x = runiform() * 10
    gen u = rnormal()
    gen y_latente = -5 + x + u
    
    * Crear muestras truncada y censurada
    gen y_truncada = y_latente if y_latente > 0
    gen y_censurada = cond(y_latente > 0, y_latente, 0)
    
    * Estimaciones y retorno de coeficientes
    reg y_latente x
    return scalar b_mco = _b[x]
    
    reg y_truncada x
    return scalar b_mco_trunc = _b[x]
    
    reg y_censurada x
    return scalar b_mco_cens = _b[x]
    
    tobit y_censurada x, ll(0)
    return scalar b_tobit = _b[x]
    
    truncreg y_truncada x, ll(0)
    return scalar b_truncreg = _b[x]
end

	* Ejecutar simulaciones (500 repeticiones)
	simulate b_mco=r(b_mco) b_mco_trunc=r(b_mco_trunc) b_mco_cens=r(b_mco_cens) ///
			 b_tobit=r(b_tobit) b_truncreg=r(b_truncreg), reps(500): simular_modelos
		 
twoway ///
    (kdensity b_mco, lcolor(blue) lwidth(medthick)) ///
    (kdensity b_mco_trunc, lcolor(red)) ///
    (kdensity b_mco_cens, lcolor(green)) ///
    (kdensity b_tobit, lcolor(purple)) ///
    (kdensity b_truncreg, lcolor(orange)), ///
    legend(order(1 "MCO Original" 2 "MCO Truncado" 3 "MCO Censurado" 4 "Tobit" 5 "Truncreg")) ///
    xline(1, lcolor(black)) ///
    title("Distribución de los Coeficientes de x (β)") ///
    subtitle("500 simulaciones") ///
    xtitle("Valor de β") ytitle("Densidad")
	
	
*** b) Repita el proceso anterior con una muestra de 1000 observaciones ¿Mantiene las conclusiones del literal anterior?	
	*****************************
	* CON 1000 OBSERVACIONES
	*****************************
	clear all 

	set seed 12345
	set obs 1000
	gen x = runiform()*10
	gen u = rnormal()
	
	gen y_latente= -5 + x + u
	gen y_original = y_latente
	gen y_truncada = y_latente if y_latente > 0
	gen y_censurada = cond(y_latente > 0, y_latente, 0)
	
	summarize y_original y_censurada y_truncada 
	//Si la truncación es desde abajo, entonces la media de la variable truncada es mayor que la media de la original. La truncación reduce la varianza en comparación con la varianza en la distribución no truncada. 
	
		// ESTIMACIÓN MCO
	* 1era estimación MCO datos originales
	reg y_original x
	estimate store MCO1
	* 2da estimación MCO truncada
	reg y_truncada x
	estimate store MCO2_T
	* 3era estimación MCO censurada
	reg y_censurada x
	estimate store MCO3_C
	
	
	twoway ///
    (lfit y_original x, lcolor(blue) lwidth(medthick)) ///
    (lfit y_truncada x, lcolor(red) lwidth(medthick)) ///
    (lfit y_censurada x, lcolor(green) lwidth(medthick)), ///
    legend(order(2 "MCO Original" 4 "MCO Truncado" 6 "MCO Censurado")) ///
    title("Comparación de MCO vs. Datos Truncados/Censurados") ///
    xtitle("x") ytitle("y")
		
	// ESIMACIÓN CENSURADA Y TRUNCADA
	*La censura está a la izquierda en cero, usamos TOBIT
	tobit y_censurada x, ll(0) vce (robust) 
	estimates store CENSURADA
	truncreg  y_truncada x, ll(0) vce (robust)
	estimates store TRUNCAMIENTO

	esttab MCO1 MCO2_T MCO3_C CENSURADA TRUNCAMIENTO, ///
    b(%9.3f) se(%9.3f) stats(N) mtitle ///
    title("Comparación de Estimadores") ///
    coeflabels(x "Coeficiente de x" _cons "Intercepto")
