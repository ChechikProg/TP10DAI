|N°|Archivo|Problema|Cómo lo detectaron|Solución aplicada|
|---|---|---|---|---|
|1|app.js|Ruta auth mal escrita|404|Se cambió a /api/auth|
|2|app.js|Faltaba express.json|Body vacío|Se agregó middleware|
|3|authMiddleware|Validación JWT incorrecta|Permitía acceso|Se usó jwt.verify|
|4|token.js|module.export y secret mal|Error import|Se corrigió export y secret|
|5|authController|compare invertido|Login fallaba|Se invirtieron parámetros|
|6|userRoutes|Middleware después|req.user undefined|Se cambió orden|
|7|authController| return repetido| salto el error en esa linea| borrar uno de los dos|
|8|userRoutes| , repetida| salto el error en esa linea| borrar una de las dos|