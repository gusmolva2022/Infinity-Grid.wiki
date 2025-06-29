<html>
<body>
<!--StartFragment--><html><head></head><body><p>Aquí tienes una “reference card” rápida de <code inline="">crontab</code> para que la tengas siempre a mano:</p>
<hr>
<h2>1. Editar el crontab</h2>
<pre><code class="language-bash"># para el usuario actual
crontab -e

# listar tareas instaladas
crontab -l

# borrar todas las tareas
crontab -r
</code></pre>
<hr>
<h2>2. Sintaxis de una línea</h2>
<pre><code>┌──────── minute (0–59)
│ ┌────── hour (0–23)
│ │ ┌──── day of month (1–31)
│ │ │ ┌── month (1–12)
│ │ │ │ ┌ day of week (0–7) (Domingo=0 ó 7)
│ │ │ │ │
* * * * *  comando a ejecutar
</code></pre>
<ul>
<li>
<p><strong>∗</strong> significa “cada valor posible”</p>
</li>
<li>
<p>Puedes usar rangos (<code inline="">1-5</code>), listas (<code inline="">0,15,30,45</code>), y pasos (<code inline="">*/10</code> = cada 10)</p>
</li>
</ul>
<hr>
<h2>3. Strings especiales</h2>

String | Equivalente
-- | --
@reboot | al arrancar el sistema
@yearly | 0 0 1 1 *  (una vez al año)
@monthly | 0 0 1 * *  (una vez al mes)
@weekly | 0 0 * * 0  (una vez a la semana)
@daily | 0 0 * * *  (cada día a medianoche)
@hourly | 0 * * * *  (cada hora en minuto 0)


<hr>
<h2>5. Variables de entorno</h2>
<p>Puedes definir al inicio del crontab líneas como:</p>
<pre><code class="language-bash">SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
MAILTO=admin@tudominio.com
</code></pre>
<ul>
<li>
<p><strong>MAILTO</strong>: a quién enviar la salida (vacío ⇒ no envía correo).</p>
</li>
</ul>
<hr>
<p>Guárdala como tu guía rápida para gestionar tareas programadas con cron.</p></body></html><!--EndFragment-->
</body>
</html>